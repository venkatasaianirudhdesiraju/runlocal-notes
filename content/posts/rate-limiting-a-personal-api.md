---
title: "Rate Limiting Your Own API Without Overbuilding It"
description: "Rate Limiting Your Own API Without Overbuilding It"
date: "2026-12-04"
tags: ["api-design", "rate-limiting"]
draft: true
---

## Rate Limiting Your Own API Without Overbuilding It

When building a self-hosted API, one of the most important considerations is how to prevent abuse and protect your resources. One common approach is to implement rate limiting, which restricts the number of requests a client can make within a certain timeframe. In this post, we'll show you how to add a simple token-bucket rate limiter to your API in a few hours.

### Why Not Overbuild?

Before we dive into the code, let's talk about why you might want to avoid overcomplicating your rate limiter. Many rate limiting solutions involve setting up complex APIs, implementing webhooks, and integrating with third-party services. Not only can this be time-consuming, but it also introduces additional dependencies and potential points of failure.

In contrast, a simple token-bucket rate limiter is a straightforward and self-contained solution that can be implemented with minimal overhead. It's perfect for small self-hosted APIs where simplicity and ease of maintenance are key.

### The Token-Bucket Algorithm

A token-bucket rate limiter works by maintaining a bucket of tokens, each representing a single request. Here's a high-level overview of how it works:

1. Each time a request is made, a token is added to the bucket.
2. If the bucket is full, the request is rejected.
3. The bucket is refilled at a fixed rate (e.g., 10 requests per second).

The key to implementing a token-bucket rate limiter is to keep track of the current token count and the refill rate.

### Code Time!

Here's a simple implementation of a token-bucket rate limiter in Python:
```python
import time

class TokenBucket:
    def __init__(self, capacity, refill_rate):
        self.capacity = capacity
        self.refill_rate = refill_rate
        self.tokens = capacity
        self.last_refill = time.time()

    def request(self):
        current_time = time.time()
        tokens_added = (current_time - self.last_refill) * self.refill_rate
        self.tokens = min(self.capacity, self.tokens + tokens_added)
        self.last_refill = current_time

        if self.tokens < 1:
            return False

        self.tokens -= 1
        return True

    def refill(self):
        self.tokens = min(self.capacity, self.tokens + (time.time() - self.last_refill) * self.refill_rate)
        self.last_refill = time.time()

# Example usage
bucket = TokenBucket(100, 10)  # 10 requests per second, max 100 tokens

while True:
    if bucket.request():
        print("Request allowed!")
    else:
        print("Rate limit exceeded!")
        time.sleep(1)  # wait before trying again
    bucket.refill()
```
This implementation uses a simple dictionary to store the current token count and refill rate. The `request` method checks if a token is available and returns `True` if so, `False` otherwise. The `refill` method updates the token count based on the elapsed time since the last refill.

### Putting it All Together

To use this rate limiter in your API, you'll need to:

1. Create a new instance of the `TokenBucket` class, passing in the desired capacity and refill rate.
2. Store the bucket instance in your API's session or cache.
3. Call the `request` method to check if a token is available before processing the request.
4. Call the `refill` method periodically (e.g., every second) to update the token count.

That's it! With this simple token-bucket rate limiter, you can protect your API from abuse without overbuilding it.