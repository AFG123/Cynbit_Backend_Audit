# Cynbit backend audit

Scope: passive observation while browsing public pages. This is a working record.

## 1. Observe what the website does

| Page | Action | Evidence collected |
| --- | --- | --- |
| [Home](https://cynbit.in/) | Opened the public homepage in a web reader | The reader reported HTML and displayed links to Careers and Blog. |
| [Careers](https://cynbit.in/careers) | Followed the Careers link | The reader reported HTML and displayed the careers introduction and employee benefits. |
| [Blog](https://cynbit.in/blog) | Inspected the blog document in DevTools | One article title appeared in the HTML heading, image alt text, and inline Next.js data. |

The reader shows page content. Determining which response delivered a particular item requires the browser Network log.

| Trigger page and action | Request path | Method | Status | Response type and contents | Transferred size | Time | Cache-Control |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Careers, main document | /careers | Unknown | Unknown | HTML with an inline script containing the Backend Developer Intern card | Unknown | Unknown | Unknown |
| Blog, main document | /blog | Unknown | 200 OK | HTML with article markup and embedded Next.js data | 21.2 kB | 1.82 s | private, no-cache, no-store, max-age=0, must-revalidate |
| Careers capture, screenshot 1 and copied headers/body | /careers/backend-developer?_rsc=jPYL0Qa2C8P6ihVI | GET | 200 | gzip-compressed text/x-component with route metadata | 0.6 kB | 233 ms | private, no-cache, no-store, max-age=0, must-revalidate |
| Careers capture, screenshot 1 | blog (with _rsc query) | Unknown | 200 | fetch; body uninspected | 0.5 kB | 261 ms | Unknown |

Screenshots 1 and 2 show different portions of the same Network log. With Fetch/XHR selected, DevTools counted 41 of 81 requests and 69.3 kB of 112 kB transferred. Cache was enabled and throttling was off. Load fired at 3.52 s. The 5.3 min finish time includes later activity. The origin of the merlin_config.json entries is unverified.

For the first capture, open Network before visiting Careers. Record the document row, then inspect Fetch/XHR. If there is no relevant request, search the document's Response for a visible heading or listing title and record the exact text and whether it appears in markup or embedded data. Repeat for Blog with a visible article title. Record absent headers as “absent” and unread values as “unknown.”

## 2. Write up what you found

**Blog article titles arrive in the document.** The title “Future of AI-Powered Customer Support Systems” appears four times in the supplied excerpts: in the HTML heading and image alt text, and in the corresponding heading and alt text inside the inline Next.js component data. The browser can display this heading from the initial HTML. The four matches are in one response. No change is justified by the repeated title alone.

**Most of the Blog document request elapsed before the first byte arrived.** DevTools showed 21.2 kB and 1.82 s for one document request. Waiting for server response took 1.33 s (about 73% of the total). Initial connection took 425.43 ms, including 211.76 ms of TLS setup (SSL in DevTools). Content Download took 0.64 ms. The observer described DNS lookup and stalled time as small; exact values were not recorded. The no-store directive instructs HTTP caches not to store this response.

**Recommendation.** If similar waits recur during normal visits, compare browser timings with server-side request timings for /blog to determine how much time the application spent preparing the response. Browser waiting time includes network latency. This single capture does not establish a slow database query, slow rendering, or the suitability of shared caching. Reducing the document size would address very little of the elapsed time in this capture.

**The Careers document includes the intern listing.** In DevTools → Doc → Response, the inline `self.__next_f.push(...)` data includes the title “Backend Developer Intern”, category “Tech Internships”, location “Remote / Jaipur”, a summary, and the link `/careers/backend-developer-intern`. The initial document therefore delivered these card fields. This excerpt does not establish whether ordinary HTML markup elsewhere in the document also contains the card. The earlier prefetch was for a different role, `/careers/backend-developer`. No change warranted from this evidence.

**Confirmed for the backend-developer row.** The Careers page prefetched route metadata for this job link. The request carried `next-url: /careers`, `next-router-prefetch: 1` and `rsc: 1`. The response named the careers route, its slug and a page marker. It contained no job description or applicant record. The Vary header included router state, prefetch headers, RSC and Accept-Encoding. This accounts for one of the small background requests. No change is warranted from this sample. Other rows still require their own evidence.

Careers produced a cluster of small fetches named after roles and navigation destinations. Several share a script initiator and an _rsc query parameter. This is consistent with fetching route data ahead of navigation. Prefetching can speed up later clicks while using bandwidth for destinations a visitor never opens. The screenshots show successful requests but do not establish a vulnerability or a performance problem. Inspect one recorded response and its headers before proposing a change.

No backend issue established yet. For each finding, record the observation, the Network row or response excerpt supporting it, the effect on a visitor, and the proposed change. A page delivering its content in HTML can be recorded as normal behavior.

## 3. Show how you would improve it

Illustration only. If a measured listings response includes unused fields and the list view needs only IDs and titles, its handler could select those fields:

```js
const listings = await db.job.findMany({
  where: { published: true },
  select: { id: true, title: true }
})
res.json(listings)
```

This example assumes Express and a Prisma-style database client. A site-specific recommendation would need evidence about the response and its consumers.
