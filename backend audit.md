# Cynbit backend audit

I used the Network tab while browsing Cynbit's public Careers and Blog pages on 1 and 2 December 2026. The main finding was a wait of over a second for the first byte on both Blog requests I measured. I found no confirmed security issue in these captures.

## 1. What I observed

| Page and action | Method / status | What came back | Size / time |
| --- | --- | --- | --- |
| Opened /careers | Not recorded | HTML with the Backend Developer Intern title, location and link in an embedded script | Not recorded |
| Browsed Careers | GET / 200 | A background request to /careers/backend-developer returned information about the job link | 0.6 kB / 233 ms |
| Opened /blog | Method not recorded / 200 | HTML with "Future of AI-Powered Customer Support Systems" in a heading | 21.2 kB / 1.82 s |
| Clicked that article | GET / 200 | Next.js page data from /blog/future-ai-customer-support | 11.4 kB / 1.51 s |

Both Blog responses included the `no-store` cache directive.

## 2. What I found

No security issue was confirmed in the public Careers and Blog traffic I observed. I did not test authentication, authorization, or input validation.

**Most of the Blog wait happened before the download started.** On the Blog listing, the browser waited 1.33 s for the first byte, about 73% of the 1.82 s request. Downloading the response took 0.64 ms. When I clicked the article, the browser waited 1.51 s for the first byte and downloaded the response in 0.44 ms. Making these responses smaller would address very little of the time I measured. The wait includes network travel, so I would check server timings before choosing a fix.

**Careers prepared a job link in advance.** The request for /careers/backend-developer had the header `next-router-prefetch: 1`. Its response contained the route name and job slug. This explains why a job URL appeared while I was browsing the listings. On Blog, I also saw one article request before clicking and a second on click. I didn't compare their bodies, so I can't say the article content was downloaded twice. I would keep the current link behavior based on this evidence.

## 3. What I would improve

I would measure how long the server spends loading posts and compare that with the browser's wait across several normal visits. For example, the team could add a timing header around its existing data-loading step. This JavaScript example assumes a handler with a response object named `res`.

```js
const start = performance.now();
const posts = await loadPublishedPosts();
const duration = performance.now() - start;
res.setHeader("Server-Timing", "posts;dur=" + duration.toFixed(1));
```

The team could then read the time spent loading posts in DevTools. If that step consistently accounts for most of the wait, I would inspect the data read first. If it is quick, I would measure page rendering and delivery next.
