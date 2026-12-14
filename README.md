# Static Website Deployment to Amazon S3 with GitHub Actions OIDC

This repository deploys a static HTML page to Amazon S3 from GitHub Actions. AWS authentication uses GitHub's OpenID Connect (OIDC) integration and a dedicated IAM role; the workflow does not store long-lived AWS access keys.

## Architecture

```text
Developer push to main
        |
        v
GitHub Actions workflow
        |
        | OIDC token
        v
AWS STS AssumeRoleWithWebIdentity
        |
        v
Dedicated IAM deployment role
        |
        v
Amazon S3 static website bucket
```

## What the workflow does

1. Checks out the repository.
2. Requests an OIDC token from GitHub Actions.
3. Assumes the configured AWS IAM role using temporary credentials.
4. Copies the website entry point (`index.html`) to the S3 bucket.

The deployment is intentionally limited to the website entry point rather than synchronising the entire source repository to a public bucket.

## Prerequisites

- An AWS account and an S3 bucket configured for the intended static website delivery model.
- GitHub's OIDC identity provider registered in AWS IAM.
- An IAM role trusted by the GitHub OIDC provider.
- The role ARN and AWS region configured in `.github/workflows/aws.yml`.

## IAM configuration

### OIDC provider

The IAM OIDC provider URL is:

`https://token.actions.githubusercontent.com`

The audience used by the AWS credentials action is:

`sts.amazonaws.com`

The provider ARN has this form:

`arn:aws:iam::<AWS_ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com`

### Trust policy

The role trust policy must use the OIDC provider ARN as its `Federated` principal, not an IAM role ARN. Restrict the `aud` condition to `sts.amazonaws.com` and the `sub` condition to this repository and the deployment branch.

GitHub's OIDC subject can vary with repository settings and immutable owner/repository identifiers. Use the exact `sub` claim issued for this repository; do not copy an example subject blindly.

### Permissions policy

Grant only the bucket/object actions needed by the deployment. For this workflow, uploading the website entry point requires `s3:PutObject` on the target object. Add bucket listing or deletion permissions only if the deployment design actually needs them.

Do not attach broad policies such as `AdministratorAccess`.

## Configure the workflow

Review `.github/workflows/aws.yml` and set the role ARN, region and bucket name for your environment. The current example uses the existing project values; replace them if you deploy to a different account or bucket.

The workflow grants:
- `contents: read` for checkout.
- `id-token: write` for requesting the GitHub OIDC token.

## Run locally

The workflow runs on pushes to `main`. To test the website locally, open `index.html` in a browser.

## Security notes

- No long-lived AWS access keys are stored in GitHub.
- AWS credentials are temporary and obtained through OIDC federation.
- Restrict the IAM trust policy to this repository and the intended branch.
- Keep the S3 bucket's public-access and website-delivery configuration intentional. Do not make private content public merely to make deployment work.
- Review the workflow and IAM policy together whenever the deployment scope changes.

## Troubleshooting

### `Not authorized to perform sts:AssumeRoleWithWebIdentity`

Check that:
1. The IAM OIDC provider exists and its audience includes `sts.amazonaws.com`.
2. The role trust policy uses the OIDC provider ARN as its federated principal.
3. The `aud` and `sub` conditions match the token claims from this workflow.
4. The workflow has `id-token: write`.
5. The role ARN and AWS region in the workflow are correct.

### S3 upload is denied

Confirm that the role's permissions allow `s3:PutObject` for the target bucket/object and that the bucket policy does not deny the request.

## Repository structure

```text
.
├── .github/
│   └── workflows/
│       └── aws.yml
├── index.html
└── README.md
```
