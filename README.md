git fetch origin
git checkout -b feature/shopify-seo-workflows

# package.json
cat > package.json <<'EOF'
{
  "name": "seo-enricher",
  "version": "1.0.0",
  "description": "Shopify SEO enricher scripts (OpenAI + Shopify) for GitHub Actions",
  "main": "scripts/enrich-cli.js",
  "engines": {
    "node": ">=18"
  },
  "scripts": {
    "enrich": "node scripts/enrich-cli.js --input",
    "quarterly": "node scripts/quarterly.js"
  },
  "author": "DaGonzmodgrp",
  "license": "MIT",
  "dependencies": {}
}
EOF

mkdir -p .github/workflows lib scripts

# README
cat > README.md <<'EOF'
# Shopify SEO Enricher

This repository contains Node.js scripts and GitHub Actions workflows to enrich Shopify products with SEO meta titles, meta descriptions, and image alt texts using OpenAI.

Secrets required (set these in the repository settings -> Secrets):
- OPENAI_API_KEY
- SHOPIFY_ACCESS_TOKEN
- SHOPIFY_STORE (e.g., myshop.myshopify.com)
EOF

# workflow: new product
cat > .github/workflows/shopify-new-product.yml <<'EOF'
name: Shopify SEO — New Products (Instant)

on:
  repository_dispatch:
    types: [shopify_product_create]

jobs:
  enrich:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Write product payload to file
        env:
          EVENT_PAYLOAD: ${{ toJson(github.event.client_payload) }}
        run: |
          echo "$EVENT_PAYLOAD" > /tmp/product_payload.json

      - name: Run enricher
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          SHOPIFY_ACCESS_TOKEN: ${{ secrets.SHOPIFY_ACCESS_TOKEN }}
          SHOPIFY_STORE: ${{ secrets.SHOPIFY_STORE }}
        run: |
          node scripts/enrich-cli.js --input /tmp/product_payload.json
EOF

# workflow: quarterly
cat > .github/workflows/shopify-quarterly.yml <<'EOF'
name: Shopify SEO — Existing Products (Quarterly)

on:
  schedule:
    - cron: '0 3 1 1,4,7,10 *' # 03:00 on 1st of Jan/Apr/Jul/Oct

jobs:
  quarterly:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run quarterly enricher
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          SHOPIFY_ACCESS_TOKEN: ${{ secrets.SHOPIFY_ACCESS_TOKEN }}
          SHOPIFY_STORE: ${{ secrets.SHOPIFY_STORE }}
        run: |
          node scripts/quarterly.js
EOF

# lib/openai.js
cat > lib/openai.js <<'EOF'
const OPENAI_API_URL = 'https://api.openai.com/v1/chat/completions';

async function generateSEO(product, openaiKey) {
  const title = product.title || '';
  const vendor = product.vendor || '';
  const body = (product.body_html || '').replace(/<[^>]+>/g, '').slice(0, 1000);
  const tags = (product.tags || []).join(', ');
  const variants = (product.variants || []).map(v => `${v.title || ''} (${v.price || ''})`).join('; ');
  const images = (product.images || []).map(img => ({ id: img.id, src: img.src, filename: img.filename || img.src.split('/').pop() }));

  const system = `You are a helpful SEO assistant for Shopify product pages. Produce a concise, human-friendly SEO meta title (<=60 chars) and meta description (<=160 chars). Also produce one ALT text suggestion per image. Return EXACTLY a single JSON object in the response with keys: \"meta_title\", \"meta_description\", \"image_alts\" (array of objects with keys \"image_id\" and \"alt\"), and nothing else.`;
  const user = `Product:\ntitle: ${title}\nvendor: ${vendor}\ndescription: ${body}\ntags: ${tags}\nvariants: ${variants}\nimages: ${images.map(i=>i.filename).join(', ')}\n\nReturn the JSON response.`;

  const payload = {
    model: 'gpt-4o-mini',
    messages: [
      { role: 'system', content: system },
      { role: 'user', content: user }
    ],
    temperature: 0.2,
    max_tokens: 400,
    top_p: 1
  };

  const res = await fetch(OPENAI_API_URL, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${openaiKey}`
    },
    body: JSON.stringify(payload)
  });

  if (!res.ok) {
    const t = await res.text();
    throw new Error(`OpenAI error: ${res.status} ${res.statusText} - ${t}`);
  }

  const data = await res.json();
  const choice = data.choices && data.choices[0];
  let text = '';
  if (choice) {
    text = (choice.message && choice.message.content) || choice.text || '';
  } else if (data.text) {
    text = data.text;
  }

  text = text.trim().replace(/^```json\n?|\n?```$/g, '').trim();

  let parsed;
  try {
    parsed = JSON.parse(text);
  } catch (e) {
    const m = text.match(/\{[\s\S]*\}/);
    if (m) parsed = JSON.parse(m[0]);
    else throw new Error('Could not parse JSON from OpenAI response: ' + text);
  }

  if (parsed.meta_title && parsed.meta_title.length > 60) parsed.meta_title = parsed.meta_title.slice(0, 60);
  if (parsed.meta_description && parsed.meta_description.length > 160) parsed.meta_description = parsed.meta_description.slice(0, 160);

  parsed.image_alts = parsed.image_alts || [];

  return parsed;
}

module.exports = { generateSEO };
EOF

# lib/shopify.js
cat > lib/shopify.js <<'EOF'
const SHOP_BASE = (store) => `https://${store}/admin/api/2023-10`;

async function shopifyRequest(store, token, method, path, body, params = {}) {
  const url = new URL(`${SHOP_BASE(store)}${path}`);
  Object.keys(params).forEach(k => url.searchParams.append(k, params[k]));

  const res = await fetch(url.toString(), {
    method,
    headers: {
      'Content-Type': 'application/json',
      'X-Shopify-Access-Token': token
    },
    body: body ? JSON.stringify(body) : undefined
  });

  const text = await res.text();
  let data = null;
  try { data = text ? JSON.parse(text) : null; } catch (e) { data = text; }
  if (!res.ok) {
    const err = new Error(`Shopify API error: ${res.status} ${res.statusText} - ${text}`);
    err.status = res.status;
    err.body = data;
    throw err;
  }
  return data;
}

async function listProducts(store, token, limit = 250, since_id = 0) {
  const params = { limit: String(limit) };
  if (since_id) params.since_id = String(since_id);
  return shopifyRequest(store, token, 'GET', `/products.json`, null, params);
}

async function listProductMetafields(store, token, productId, namespace, key) {
  const params = {};
  if (namespace) params.namespace = namespace;
  if (key) params.key = key;
  return shopifyRequest(store, token, 'GET', `/products/${productId}/metafields.json`, null, params);
}

async function createMetafield(store, token, productId, namespace, key, value, type = 'single_line_text_field') {
  const body = { metafield: { namespace, key, value, type } };
  return shopifyRequest(store, token, 'POST', `/products/${productId}/metafields.json`, body);
}

async function updateMetafield(store, token, metafieldId, value) {
  const body = { metafield: { id: metafieldId, value } };
  return shopifyRequest(store, token, 'PUT', `/metafields/${metafieldId}.json`, body);
}

async function upsertProductMetafield(store, token, productId, namespace, key, value, type) {
  const existing = await listProductMetafields(store, token, productId, namespace, key);
  const metafields = existing && existing.metafields ? existing.metafields : [];
  if (metafields.length > 0) {
    const mf = metafields[0];
    return updateMetafield(store, token, mf.id, value);
  }
  return createMetafield(store, token, productId, namespace, key, value, type);
}

async function updateImageAlt(store, token, productId, imageId, alt) {
  const body = { image: { id: imageId, alt } };
  return shopifyRequest(store, token, 'PUT', `/products/${productId}/images/${imageId}.json`, body);
}

module.exports = {
  shopifyRequest,
  listProducts,
  listProductMetafields,
  upsertProductMetafield,
  updateImageAlt
};
EOF

# scripts/enricher.js
cat > scripts/enricher.js <<'EOF'
const { generateSEO } = require('../lib/openai');
const { upsertProductMetafield, updateImageAlt } = require('../lib/shopify');

async function enrichProduct(product, opts = {}) {
  const { openaiKey, shopifyStore, shopifyToken } = opts;
  if (!openaiKey) throw new Error('openaiKey is required');
  if (!shopifyStore) throw new Error('shopifyStore is required');
  if (!shopifyToken) throw new Error('shopifyToken is required');

  const p = product && product.product ? product.product : product;
  if (!p || !p.id) throw new Error('product with id is required');

  const seo = await generateSEO(p, openaiKey);

  await upsertProductMetafield(shopifyStore, shopifyToken, p.id, 'seo', 'meta_title', seo.meta_title || '', 'single_line_text_field');
  await upsertProductMetafield(shopifyStore, shopifyToken, p.id, 'seo', 'meta_description', seo.meta_description || '', 'multi_line_text_field');

  const imageAlts = seo.image_alts || [];
  for (const ia of imageAlts) {
    if (!ia.image_id || !ia.alt) continue;
    try {
      await updateImageAlt(shopifyStore, shopifyToken, p.id, ia.image_id, ia.alt);
    } catch (e) {
      console.error(`Failed to update image ${ia.image_id} alt for product ${p.id}:`, e.message || e);
    }
  }

  const now = new Date().toISOString();
  await upsertProductMetafield(shopifyStore, shopifyToken, p.id, 'seo', 'last_enriched_at', now, 'single_line_text_field');

  return { productId: p.id, seo };
}

module.exports = { enrichProduct };
EOF

# scripts/enrich-cli.js
cat > scripts/enrich-cli.js <<'EOF'
#!/usr/bin/env node
const fs = require('fs');
const path = require('path');
const { enrichProduct } = require('./enricher');

async function main() {
  const argv = process.argv.slice(2);
  const inputIndex = argv.indexOf('--input');
  let inputPath = null;
  if (inputIndex !== -1 && argv[inputIndex + 1]) {
    inputPath = argv[inputIndex + 1];
  }

  let raw = '';
  if (inputPath) {
    raw = fs.readFileSync(path.resolve(inputPath), 'utf8');
  } else {
    raw = fs.readFileSync(0, 'utf8');
  }

  if (!raw) {
    console.error('No input product JSON provided');
    process.exit(2);
  }

  let product;
  try { product = JSON.parse(raw); } catch (e) { console.error('Invalid JSON input'); process.exit(2); }

  const openaiKey = process.env.OPENAI_API_KEY;
  const shopifyToken = process.env.SHOPIFY_ACCESS_TOKEN;
  const shopifyStore = process.env.SHOPIFY_STORE;

  try {
    const res = await enrichProduct(product, { openaiKey, shopifyToken, shopifyStore });
    console.log('Enriched product:', JSON.stringify(res, null, 2));
  } catch (e) {
    console.error('Enrichment failed:', e.message || e);
    process.exit(1);
  }
}

if (require.main === module) main();
EOF

# scripts/quarterly.js
cat > scripts/quarterly.js <<'EOF'
#!/usr/bin/env node
const { enrichProduct } = require('./enricher');
const { listProducts } = require('../lib/shopify');

async function sleep(ms) { return new Promise(r => setTimeout(r, ms)); }

async function main() {
  const openaiKey = process.env.OPENAI_API_KEY;
  const shopifyToken = process.env.SHOPIFY_ACCESS_TOKEN;
  const shopifyStore = process.env.SHOPIFY_STORE;

  if (!openaiKey || !shopifyToken || !shopifyStore) {
    console.error('OPENAI_API_KEY, SHOPIFY_ACCESS_TOKEN, and SHOPIFY_STORE must be set');
    process.exit(2);
  }

  let since_id = 0;
  let total = 0;
  try {
    while (true) {
      const data = await listProducts(shopifyStore, shopifyToken, 250, since_id);
      const products = (data && data.products) || [];
      if (products.length === 0) break;

      for (const p of products) {
        try {
          console.log(`Enriching product ${p.id} - ${p.title}`);
          await enrichProduct(p, { openaiKey, shopifyToken, shopifyStore });
          total++;
        } catch (e) {
          console.error(`Failed enriching product ${p.id}:`, e.message || e);
        }
        await sleep(500);
      }

      since_id = products[products.length - 1].id;
      if (products.length < 250) break;
    }

    console.log(`Done. Enriched ${total} products.`);
  } catch (e) {
    console.error('Quarterly run failed:', e.message || e);
    process.exit(1);
  }
}

if (require.main === module) main();
EOF

chmod +x scripts/enrich-cli.js scripts/quarterly.js

git add .
git commit -m "Add Shopify SEO enricher scripts and GitHub Actions workflows"
git push -u origin feature/shopify-seo-workflows
