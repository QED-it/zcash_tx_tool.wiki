## Running tx-tool
You can run the tx-tool locally, using the instruction provided in the repo ([here](http://dev.zebra.zsa-test.net/))

You can also use the following pipeline to run the tx-tool using Github actions:
https://github.com/QED-it/zcash_tx_tool/actions/workflows/run-tx-tool.yaml
You’ll need to click Run workflow, and set the configurations you want to use.
By default we connect to our zebra node, and use the “latest” tx-tool docker image from its [ECR repo](https://eu-central-1.console.aws.amazon.com/ecr/repositories/public/496038263219/tx-tool?region=eu-central-1).



## Running information
When running the tx-tool (on a modern version, post [this](https://github.com/QED-it/zcash_tx_tool/pull/32) PR) you’ll see information regarding the current version of code running (Git tag & commit) and also the network configuration tx-tool will use (which zebra node it will connect to)