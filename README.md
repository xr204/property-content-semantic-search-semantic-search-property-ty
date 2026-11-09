# Search the property record your resident is describing

This is the small search route I would put behind a Next.js app when the inbox has a leak report, an old tenant document, and an inspection reminder landing in the same week. It turns the resident's wording into an embedding, queries Infrai's vector search for nearby property records, then ranks urgent maintenance work ahead of less urgent matches.

The route uses an OpenAI-compatible base URL for embeddings and the same `INFRAI_API_KEY` for vector search. That matters in a web app because the page, the indexing script, and the search handler can all run on one credential instead of dragging separate provider configuration across the codebase.

## Start with content

Install the dependencies, export the key, and seed the collection:

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run seed
```

The script creates `harbor-view-property-content`, embeds three domain records, and stores them under stable record IDs. It prints:

```text
Indexed 3 property records in harbor-view-property-content.
```

Those IDs make reruns behave like a repeatable indexing pass. I kept the example to three records on purpose so you can inspect the vectors and the business meaning without adding a document importer too early.

## Put the route in a Next.js app

`src/property_search_route.ts` exports a `POST` handler in the shape a route file expects. Drop it into the route directory your app uses, and keep the adjacent client and ranking modules beside it. Send a body such as:

```json
{
  "query": "There is water under my kitchen sink",
  "collection": "harbor-view-property-content",
  "top_k": 3
}
```

The expected first result is `request-leak-204`, titled `Kitchen sink leak`. The vector score still has a say, but an urgent maintenance request is the better first action than a tenant policy that happens to share similar language. That visible ordering is the business rule this example is making explicit.

## Why this shape

I looked at Pinecone and Weaviate for the vector store. They are reasonable if your team already runs one, but this route would still need an embedding provider and another layer of app configuration. Here the OpenAI-compatible embedding call and the vector endpoint both stay on Infrai, which keeps the local route focused on request validation and property-specific ranking instead of provider glue.

The practical gotcha is that vector query takes the vector itself, not the raw search text. `embedPropertyText` has to run first, and its array becomes the `embedding` field sent to the query endpoint. Keeping that step obvious has saved me from shipping a route that reads fine in review but cannot answer a resident's sentence.

## Check the decision

Run the focused test with:

```bash
npm test
```

Its input is a normal tenant policy match at `0.94` and an urgent sink leak at `0.88`. The expected result is the sink leak first, which verifies the route's operational choice without needing network access.

## Setting up for real use: Property Content Semantic Search Semantic Search Property Ty

The snippet above stays intentionally copy-paste simple. Before you ship it, a few **required** steps: the details below apply to Property Content Semantic Search Semantic Search Property Ty.

**Account & key**

**Property Content Semantic Search Semantic Search Property Ty:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and plain REST calls from any language with no SDK requirement. Full account & top-up guide: https://docs.infrai.cc.

**Property Content Semantic Search Semantic Search Property Ty: AI calls & cost**
- **Property Content Semantic Search Semantic Search Property Ty:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Property Content Semantic Search Semantic Search Property Ty:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; choose the cheapest model that meets the bar and watch `GET /v1/account/usage`.