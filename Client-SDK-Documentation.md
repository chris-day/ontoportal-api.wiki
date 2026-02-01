# Client SDK Documentation

## Purpose
Provide install and usage guidance for each client library.

## Python client

### Installation
```bash
pip install ontoportal-client
```

### Client initialization
```python
from ontoportal_client import Client
client = Client(api_key="YOUR_KEY")
```

### Common usage
```python
results = client.search(q="melanoma", require_exact_match=True)
```

## Node.js client

### Installation
```bash
npm install ontoportal-client
```

### Client initialization
```js
const { OntoPortalClient } = require("ontoportal-client");
const client = new OntoPortalClient({ apiKey: "YOUR_KEY" });
```

### Common usage
```js
const results = await client.search({ q: "melanoma" });
```

## Java client

### Installation
Add the SDK JAR to your build tool (Maven or Gradle).

### Client initialization
```java
OntoPortalClient client = new OntoPortalClient("YOUR_KEY");
```

### Common usage
```java
SearchResponse results = client.search("melanoma");
```
