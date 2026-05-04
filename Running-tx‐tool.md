<html><head></head><body><h1>Running tx-tool</h1>
<p>You can run the tx-tool locally, using the instruction provided in the repo (<a href="https://github.com/QED-it/zcash_tx_tool#getting-started">here</a>).</p>
<p>You can also use the following pipeline to run the tx-tool using Github actions:
<a href="https://github.com/QED-it/zcash_tx_tool/actions/workflows/run-tx-tool.yaml">Link</a>.

You'll need to click Run workflow, and set the configurations you want to use.
By default we connect to our zebra node, and use the "latest" tx-tool docker image from its <a href="https://eu-central-1.console.aws.amazon.com/ecr/repositories/public/496038263219/tx-tool?region=eu-central-1">ECR repo</a>.</p>

<h2>Connecting to the Public ZSA Testnet</h2>
<p>We've made it easy to test the Zcash Shielded Assets (ZSA) and Swaps functionality by connecting directly to our public Zebra nodes, hosted by QEDIT on AWS.</p>
<p>The following endpoints are available:</p>

Endpoint | URL
-- | --
ZSA Testnet | https://dev.zebra.zsa-test.net
ZSA Swaps Testnet | https://dev.zebra-swaps.zsa-test.net


<h3>Environment Variables</h3>
<p>Set the following environment variables before running your test scenarios:</p>
<pre><code class="language-bash"># For the ZSA testnet
export ZCASH_NODE_ADDRESS=dev.zebra.zsa-test.net
export ZCASH_NODE_PORT=443
export ZCASH_NODE_PROTOCOL=https
</code></pre>
<p>Or, to connect to the ZSA Swaps testnet:</p>
<pre><code class="language-bash"># For the ZSA Swaps testnet
export ZCASH_NODE_ADDRESS=dev.zebra-swaps.zsa-test.net
export ZCASH_NODE_PORT=443
export ZCASH_NODE_PROTOCOL=https
</code></pre>
<p>Then run your test scenario as usual:</p>
<pre><code class="language-bash">cargo run --release --package zcash_tx_tool --bin zcash_tx_tool test-orchard-zsa
</code></pre>
<h3>Example Output</h3>
<pre><code>Using NetworkConfig: node_address = dev.zebra.zsa-test.net ; node_port = 443 ; protocol = https
2025-05-08T08:07:23.864492Z  INFO zcash_tx_tool::components::transactions: Starting sync from height 1
...
2025-05-08T08:08:58.961625Z  INFO zcash_tx_tool::commands::test_balances: === Balances after burning ===
2025-05-08T08:08:58.961634Z  INFO zcash_tx_tool::commands::test_balances: Account 0 balance: 990
2025-05-08T08:08:58.961638Z  INFO zcash_tx_tool::commands::test_balances: Account 1 balance: 1
</code></pre>
<h2>Running information</h2>
<p>When running the tx-tool (on a modern version, post <a href="https://github.com/QED-it/zcash_tx_tool/pull/32">this</a> PR) you'll see information regarding the current version of code running (Git tag &amp; commit) and also the network configuration tx-tool will use (which zebra node it will connect to).</p></body></html>