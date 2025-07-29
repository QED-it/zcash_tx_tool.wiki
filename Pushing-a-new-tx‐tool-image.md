## Pushing a new image
This is the ECR repository in our AWS account that holds all the images of tx-tool (QED-it AWS account)
https://eu-central-1.console.aws.amazon.com/ecr/repositories/public/496038263219/tx-tool?region=eu-central-1

You can push a new image to this repo using this Github Action
https://github.com/QED-it/zcash_tx_tool/actions/workflows/push-to-ecr.yaml

When clicking “run workflow” you’ll be asked to add a free text tag to the image you’re pushing.
Along the free text the image will also have a tag of the current git tag set, and also a tag “latest” (As pushing the image will make it the last pushed image)


After the workflow completes you can see the new image pushed in the ECR repo.
Note: We have an [automated workflow](https://github.com/QED-it/zcash_tx_tool/actions/workflows/run-tx-tool.yaml) that runs the tx-tool docker image with the 'latest' tag every 2 hours, against the zebra node URL.
When pushing a new image, you’ll update the latest tag, and make the automated pipeline use your image instead- so push a new image only if you know what you’re doing.