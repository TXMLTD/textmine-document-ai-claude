# TextMine Document AI

Find which passage supports an answer, turn pasted CSV into rows, or check a search embedding. This plugin uses the standalone TextMine Document AI service. Each call works on a small selection you provide. It cannot open a TextMine workspace, Vault, DataCase, repository or local file.

## Connect

If you have the private wrapper, open its root folder in a terminal and load it for the current Claude Code session.

```sh
claude --plugin-dir .
```

If you already installed the plugin, start a new session. When you request an operation, follow the Microsoft sign-in prompt. Check the application, region and return address on the consent screen before choosing **Allow processing**. A local callback should point to your own device at the port shown by your client. Never send a password or key in chat.

This package uses Sweden Central at `https://eu.documents.textmine.com/mcp`. For US processing, use a separate manual connection to `https://us.documents.textmine.com/mcp` in a client that supports Streamable HTTP and OAuth. Choose the intended connection before sharing text. Tokens are specific to one region.

## Try it

**Find the relevant clause**

> Use TextMine to rank these passages for “How long is the warranty?” Return the best two and quote the answer. A. The order ships within two working days. B. The warranty lasts twelve months. C. All prices exclude VAT.

The relevant passage is B. Check that the quote actually answers the question. A relevance score alone is insufficient.

**Read a quoted CSV field**

Ask TextMine to preserve blank cells and quoted commas in this table.

```csv
Item,Stock,City
"Pens, blue",5,Leeds
Notebooks,,Bristol
```

The second product has no stock value. Its city should remain in column three.

**Check a search embedding**

> Use TextMine to embed “Delivery within two working days.” Give me only the model name and vector dimension.

The result should have 768 dimensions.

## What’s included

- Rank up to 12 supplied passages. Keep the combined input below 12,000 characters.
- Parse up to 12,000 characters of CSV. Empty strings remain empty.
- Embed one passage of up to 4,096 characters.

The free preview allows five attempts per Microsoft account in each region per UTC day, shared across clients. Each region has a total limit of 200 attempts per day. Both limits reset at 00:00 UTC. An attempt sent for processing counts even if it fails. The plugin cannot charge your Marketplace subscription, purchase credits or manage billing. Access expires after 30 days and can be revoked earlier.

## Privacy and help

Use original or authorised non-sensitive text only. Exclude personal identifiers, credentials, financial and medical data, URLs and attachments. The regional service processes excerpts in memory and keeps access records and daily counts. Your connection does not grant access to the paid Document AI API. Your client controls its own history. If a request fails, share the operation and error code with support, without the input or login details.

[Setup and limits](https://documents.textmine.com/plugins) · [Disconnect in Europe](https://eu.documents.textmine.com/connections) · [Disconnect in the US](https://us.documents.textmine.com/connections) · [Privacy](https://documents.textmine.com/privacy) · [Terms](https://documents.textmine.com/terms) · [Support](https://documents.textmine.com/support)
