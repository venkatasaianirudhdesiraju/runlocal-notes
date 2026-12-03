---
title: "Streaming LLM Responses to the Browser with Next.js"
description: "Introduction"
date: "2026-12-03"
tags: ["nextjs", "streaming"]
draft: true
---

## Introduction

As we explore the potential of self-hosted LLMs, one challenge we often face is integrating these models with our frontend applications. When working with large language models, transmitting the entire response at once can be inefficient and even lead to timeouts. Streaming the model responses to the client, on the other hand, allows us to load and render the output incrementally.

In this post, we'll walk through forwarding a streamed model response from a server API route to a ReadableStream that the client can consume incrementally using Next.js.

## Prerequisites

Before diving in, make sure you have a Next.js project set up and a server-side API route to handle LLM queries. You'll also need a server-side implementation to stream the model responses.

For demonstration purposes, let's assume we have a server-side API route at `/api/llm-query` that streams the model response. Our goal is to forward this stream to the client and render the output incrementally.

## Setting up the server-side API route

First, let's assume we have a server-side API route that streams the model response using a library like `stream` or a framework that supports streaming (e.g., Express). For example:

```javascript
import { NextApiRequest, NextApiResponse } from 'next';
import { LLMClient } from 'llm-client-library'; // replace with your LLM client library

const llmClient = new LLMClient();

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { query } = req.body;
  const response = await llmClient.query(query);

  res.writeHead(200, {
    'Content-Type': 'application/octet-stream',
    'Content-Disposition': `attachment; filename="llm-response"`,
  });

  response.on('data', (chunk) => {
    res.write(chunk);
  });

  response.on('end', () => {
    res.end();
  });
}
```

This example sets up an API route that streams the model response chunk by chunk. We'll use this route to forward the stream to the client.

## Forwarding the stream to the client

Now, let's create a Next.js API route that forwards the streamed model response to the client. We'll use the `ReadableStream` API to create a stream that the client can consume incrementally.

```javascript
import { NextApiRequest, NextApiResponse } from 'next';
import axios from 'axios';

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { query } = req.body;

  const response = await axios.post('/api/llm-query', { query });

  const reader = response.data.getReader();

  res.writeHead(200, {
    'Content-Type': 'application/octet-stream',
    'Content-Disposition': `attachment; filename="llm-response"`,
  });

  async function feedChunks() {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      res.write(value);
    }
  }

  feedChunks();

  res.on('finish', () => {
    reader.cancel();
  });
}
```

In this example, we use `axios` to make a POST request to the server-side API route, which streams the model response. We then create a `ReadableStream` instance using the `reader` object and forward the stream to the client using the `res.write()` method.

## Consuming the stream in the client

Finally, let's update our client-side code to consume the streamed model response incrementally. We'll use the `ReadableStream` API to read the response chunk by chunk and render the output as it becomes available.

```javascript
import { useEffect, useState } from 'react';

const LLMResponseConsumer = () => {
  const [response, setResponse] = useState('');

  useEffect(() => {
    const reader = new ReadableStream().getReader();

    fetch('/api/llm-query', {
      method: 'POST',
      body: JSON.stringify({ query: 'Hello, LLM!' }),
    })
      .then((response) => response.arrayBuffer())
      .then((arrayBuffer) => {
        const reader = new ReadableStream().getReader();
        const chunks = [];

        reader.read().then(({ done, value }) => {
          if (done) {
            const output = chunks.join('');
            setResponse(output);
          } else {
            chunks.push(value);
            reader.read().then(({ done, value }) => {
              if (done) {
                const output = chunks.join('');
                setResponse(output);
              } else {
                chunks.push(value);
              }
            });
          }
        });
      });

    return () => {
      reader.cancel();
    };
  }, []);

  return (
    <div>
      <h1>LLM Response:</h1>
      <pre>{response}</pre>
    </div>
  );
};
```

In this example, we use the `ReadableStream` API to read the response chunk by chunk and update the state with the output as it becomes available. We then render the output in a `div` element.

That's it! By following these steps, you should now have a Next.js application that streams LLM responses to the client incrementally.