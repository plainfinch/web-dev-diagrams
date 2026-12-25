<picture><source media="(prefers-color-scheme: dark)" srcset="img/banner-dark.webp"><img src="img/banner.webp" alt="Web Dev Diagrams: free pictures for slides, posts and classes"></picture>

# Web Development Diagrams

24 diagrams about how the web works, free to use in slides, handouts, blog posts and videos. Each one shows real code or real data, and each comes in a light and a dark version.

They were drawn for [PlainFinch](https://plainfinch.com/), a free site where people learn to build websites. These are the ones that make sense on their own, without the page around them.

**Jump to:** [JavaScript](#javascript) · [CSS](#css) · [Git](#git) · [SQL](#sql) · [Servers](#servers) · [Web Security](#web-security) · [Web Performance](#web-performance) · [Search](#search) · [Accessibility](#accessibility) · [Testing](#testing) · [Command Line](#command-line)

## <img src="img/use.svg" width="26" alt=""> How to Use One

1. Click **Light** or **Dark** under a diagram and download the file.
2. Put it in your slides, post or handout.
3. Credit PlainFinch near the picture, with a link.

Here's a credit line you can copy:

```html
Diagram: <a href="https://plainfinch.com/">PlainFinch</a>,
<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
```

Link to the home page, or to the page the diagram came from. [diagrams.csv](diagrams.csv) lists that page for every picture, along with alt text you can paste in for people who use a screen reader.

You can crop, translate or redraw them. Just say that you changed it.

## JavaScript

### What Typeof Tells You

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/primitives-objects-typeof-dark.webp"><img src="diagrams/primitives-objects-typeof.webp" width="760" alt="JavaScript values in two families. Primitives hold one value and are copied: string, number, boolean, null, undefined, bigint and symbol. Objects hold many values and are shared by reference: plain objects, arrays, functions, dates and maps. typeof tells them apart, with two surprises: typeof null is object and typeof an array is object."></picture>

Primitives are copied, objects are shared. `typeof` mostly tells them apart, except for `null` and arrays.

[Light](diagrams/primitives-objects-typeof.webp) · [Dark](diagrams/primitives-objects-typeof-dark.webp)

### Why a Global Regex Gives Different Answers

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/regex-global-flag-test-lastindex-dark.webp"><img src="diagrams/regex-global-flag-test-lastindex.webp" width="760" alt="The g flag trap with test. A global pattern remembers lastIndex. The first test on rye bread is true and sets lastIndex to 3. The second test, on rye roll, starts searching at position 3 and returns false, although the text clearly contains rye. Without g, test starts from 0 every time."></picture>

A pattern with g remembers where its last match ended, so reusing it with test can return false for text that matches. Leave g off for test.

[Light](diagrams/regex-global-flag-test-lastindex.webp) · [Dark](diagrams/regex-global-flag-test-lastindex-dark.webp)

## CSS

### Which CSS Rule Wins

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/specificity-ladder-which-rule-wins-dark.webp"><img src="diagrams/specificity-ladder-which-rule-wins.webp" width="760" alt="Which CSS rule wins, from weakest to strongest. An element selector such as p scores 0,0,1. A class, attribute or pseudo-class such as .note scores 0,1,0. An id such as #intro scores 1,0,0. Inline style beats all selectors, and !important beats normal declarations. When scores tie, the rule written later wins."></picture>

Specificity from weakest to strongest. Most clashes are settled by the score; ties go to the later rule.

[Light](diagrams/specificity-ladder-which-rule-wins.webp) · [Dark](diagrams/specificity-ladder-which-rule-wins-dark.webp)

## Git

### Where Git Keeps Your Work

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/four-places-commands-move-work-dark.webp"><img src="diagrams/four-places-commands-move-work.webp" width="760" alt="The four places your work lives in Git and the commands that move it. git add moves changes from your folder to staging, git commit records them in your local history, git push sends commits to the remote such as GitHub, and git pull brings the remote commits back. git restore undoes changes in your folder."></picture>

Your folder, staging, your local history and the remote. Almost every Git command moves work between two of them.

[Light](diagrams/four-places-commands-move-work.webp) · [Dark](diagrams/four-places-commands-move-work-dark.webp)

## SQL

### The Order a Query Really Runs

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/query-run-order-seven-steps-dark.webp"><img src="diagrams/query-run-order-seven-steps.webp" width="760" alt="The order SQL runs a query, which differs from the order you write it: FROM picks the table, WHERE filters rows, GROUP BY makes groups, HAVING filters groups, SELECT builds the columns, ORDER BY sorts and LIMIT keeps the first rows."></picture>

The order a database runs each part of a query. Reading a broken query in this order usually shows the problem.

[Light](diagrams/query-run-order-seven-steps.webp) · [Dark](diagrams/query-run-order-seven-steps-dark.webp)

## Servers

### One Request Through an Express Server

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/express-request-middleware-route-response-dark.webp"><img src="diagrams/express-request-middleware-route-response.webp" width="760" alt="The life of one request in an Express app. The request passes through middleware in the order it was registered, such as express.json and cookieParser. Express finds the first route whose method and path match, the handler reads req.params, req.query and req.body, and it ends with one response such as res.status(201).json(item). If no route matches, Express sends 404."></picture>

Every request runs through your middleware, then the first matching route, which must send exactly one response.

[Light](diagrams/express-request-middleware-route-response.webp) · [Dark](diagrams/express-request-middleware-route-response-dark.webp)

### 400, 401, 403 or 404

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/choosing-400-401-403-404-dark.webp"><img src="diagrams/choosing-400-401-403-404.webp" width="760" alt="Choosing between 400, 401, 403 and 404 by asking what the client would need to change. Missing or malformed data: 400, fix the data. Not logged in: 401, logging in might help. Logged in but not allowed, like a member opening the admin page: 403, logging in again will not help. The thing does not exist: 404."></picture>

Each 4xx code tells the client something different: fix the data, log in, stop trying, or the thing is not there.

[Light](diagrams/choosing-400-401-403-404.webp) · [Dark](diagrams/choosing-400-401-403-404-dark.webp)

### Why SHA-256 Is Too Fast for Passwords

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/sha256-versus-scrypt-guess-speed-dark.webp"><img src="diagrams/sha256-versus-scrypt-guess-speed.webp" width="760" alt="Guesses per second against a stolen password table. With SHA-256, one graphics card tries billions of guesses a second and most real passwords fall within hours. With scrypt or Argon2id, which are slow on purpose and use a lot of memory, the same hardware manages a few thousand."></picture>

SHA-256 lets an attacker try billions of passwords a second. scrypt and Argon2id cut that to a few thousand, which is the whole point of a password hash.

[Light](diagrams/sha256-versus-scrypt-guess-speed.webp) · [Dark](diagrams/sha256-versus-scrypt-guess-speed-dark.webp)

## Web Security

### What a Hash Does

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/hash-one-way-one-letter-changes-all-dark.webp"><img src="diagrams/hash-one-way-one-letter-changes-all.webp" width="760" alt="What a hash does, with real SHA-256 outputs. kingfisher42 always gives 767c2823 and so on. Changing one character to kingfisher43 gives a completely different result, 1cae20f1 and so on. There is no function that turns a hash back into the password. At sign-in the site hashes what was typed and compares it with the stored hash."></picture>

Real SHA-256 outputs: the same password always gives the same hash, one changed letter gives a different one, and nothing turns a hash back. Sign-in works by hashing again and comparing.

[Light](diagrams/hash-one-way-one-letter-changes-all.webp) · [Dark](diagrams/hash-one-way-one-letter-changes-all-dark.webp)

### How a Login Session Works

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/session-id-cookie-server-store-dark.webp"><img src="diagrams/session-id-cookie-server-store.webp" width="760" alt="How a session remembers a member. The browser holds only a cookie, sid, with a random id. The server keeps the session store, where that id maps to the member&#x27;s data, such as memberId 42. On each request express-session looks up the id and fills in req.session."></picture>

The cookie carries only a random id. Who the member is lives in the server's session store, looked up on every request.

[Light](diagrams/session-id-cookie-server-store.webp) · [Dark](diagrams/session-id-cookie-server-store-dark.webp)

### How SameSite Stops a Forged Form

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/forged-form-samesite-lax-dark.webp"><img src="diagrams/forged-form-samesite-lax.webp" width="760" alt="A hidden form on evil.example posts to the bakery account page. Without SameSite, some browsers attach the bakery login cookie, so the bakery changes the address as if the customer asked. With SameSite Lax, the cookie stays behind on a cross-site POST, the request arrives logged out and the change is refused."></picture>

SameSite decides whether a request that starts on another site carries the login cookie. With Lax, a forged form arrives logged out.

[Light](diagrams/forged-form-samesite-lax.webp) · [Dark](diagrams/forged-form-samesite-lax-dark.webp)

### Mixed Content, Blocked or Upgraded

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/mixed-content-blocked-upgraded-dark.webp"><img src="diagrams/mixed-content-blocked-upgraded.webp" width="760" alt="Mixed content on an https page. An http script or stylesheet is blocked outright, so a map can stop working. An http image is upgraded to https automatically, and dropped if that fails. The fix is the same for each: an https link, or a path on your own site."></picture>

Scripts and stylesheets over http are blocked; images are upgraded or dropped. Changing each link to https fixes all of them.

[Light](diagrams/mixed-content-blocked-upgraded.webp) · [Dark](diagrams/mixed-content-blocked-upgraded-dark.webp)

### Safe and Unsafe Database Calls

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/db-calls-glued-versus-placeholders-dark.webp"><img src="diagrams/db-calls-glued-versus-placeholders.webp" width="760" alt="Five database calls judged. Two glue visitor text into the SQL, with plus or a template string, and are unsafe. Gluing in an id is unsafe too, because the browser can send anything. A fixed string with question marks and a separate list of values is safe, for searches and for inserts."></picture>

Any `+` or `${}` inside the SQL string is a red flag. A fixed string with `?` and a separate list of values is the safe shape.

[Light](diagrams/db-calls-glued-versus-placeholders.webp) · [Dark](diagrams/db-calls-glued-versus-placeholders-dark.webp)

## Web Performance

### Core Web Vitals Thresholds

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/core-web-vitals-thresholds-dark.webp"><img src="diagrams/core-web-vitals-thresholds.webp" width="760" alt="Core Web Vitals thresholds, measured at the 75th percentile of real visits. Largest Contentful Paint: good up to 2.5 seconds, needs improvement up to 4 seconds, poor above. Interaction to Next Paint: good up to 200 milliseconds, needs improvement up to 500, poor above. Cumulative Layout Shift: good up to 0.1, needs improvement up to 0.25, poor above."></picture>

The three Core Web Vitals and their thresholds. A page passes when three in four real visits are in the good range.

[Light](diagrams/core-web-vitals-thresholds.webp) · [Dark](diagrams/core-web-vitals-thresholds-dark.webp)

### Where a Script Tag Should Go

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/script-head-body-defer-compared-dark.webp"><img src="diagrams/script-head-body-defer-compared.webp" width="760" alt="Three places for a script compared. A plain script in the head starts downloading early but stops the parser and painting until it runs. A plain script at the end of the body lets content paint first, but its download starts late and it still stops the parser there. A deferred script in the head starts downloading early, never stops the parser and runs in page order after the HTML is read."></picture>

A script at the end of the body was the old fix. defer in the head downloads just as early as a plain head script and never holds up the page.

[Light](diagrams/script-head-body-defer-compared.webp) · [Dark](diagrams/script-head-body-defer-compared-dark.webp)

### What the 75th Percentile Means

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/lcp-75th-percentile-explained-dark.webp"><img src="diagrams/lcp-75th-percentile-explained.webp" width="760" alt="Twenty visits&#x27; LCP lined up from fastest to slowest. The median sits in the middle. The 75th percentile is three quarters of the way along: 15 of 20 visits were at least that fast. If a quarter of visitors are on slow phones at 8 seconds, the 75th percentile sits among them. Good LCP is 2.5 seconds or less."></picture>

The 75th percentile is the visit three quarters of the way from fastest to slowest. Slow phones pull it up, so the median alone can look misleadingly good.

[Light](diagrams/lcp-75th-percentile-explained.webp) · [Dark](diagrams/lcp-75th-percentile-explained-dark.webp)

## Search

### Crawl, Index, Rank, Result

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/crawl-index-rank-result-levers-dark.webp"><img src="diagrams/crawl-index-rank-result-levers.webp" width="760" alt="The four stages a page passes through in search and what you control at each. Crawl: links, the sitemap and robots.txt. Index: noindex, canonical tags and useful, unique content. Rank: relevance to the search and helpful content. Result: the title, meta description and structured data shape how it looks."></picture>

Nearly everything in search work belongs to one of these four stages.

[Light](diagrams/crawl-index-rank-result-levers.webp) · [Dark](diagrams/crawl-index-rank-result-levers-dark.webp)

### Robots.txt Groups Don't Add Up

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/robots-txt-groups-do-not-add-up-dark.webp"><img src="diagrams/robots-txt-groups-do-not-add-up.webp" width="760" alt="A crawler follows only the group that names it most specifically. With a star group that blocks /order/ and a Googlebot group that blocks /drafts/, Googlebot reads only its own group, so /order/ is open to Google. Repeating the shared rule in the Googlebot group fixes it."></picture>

Rules from different groups never add together. Name a crawler and it reads only that group, so copy the shared rules into it, or keep one * group.

[Light](diagrams/robots-txt-groups-do-not-add-up.webp) · [Dark](diagrams/robots-txt-groups-do-not-add-up-dark.webp)

### Which Status Code a Moved Page Needs

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/redirect-and-missing-page-status-codes-dark.webp"><img src="diagrams/redirect-and-missing-page-status-codes.webp" width="760" alt="Status codes for pages that move or go away. 301 and 308: moved for good, the new address shows in search. 302 and 307: moved for now, the old address may stay in results. 404: not found, dropped from results. 410: gone on purpose, dropped, sometimes a little faster. A soft 404 says missing but answers 200, so it is fetched again and again."></picture>

Use 301 for a permanent move and 404 or 410 for a page that is gone. A missing page that answers 200 becomes a soft 404 and wastes crawls.

[Light](diagrams/redirect-and-missing-page-status-codes.webp) · [Dark](diagrams/redirect-and-missing-page-status-codes-dark.webp)

## Accessibility

### When to Group Form Fields

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/when-to-group-form-fields-dark.webp"><img src="diagrams/when-to-group-form-fields.webp" width="760" alt="When to group form fields. A set of radio buttons: always group with fieldset and legend. Several checkboxes answering one question: group. A single checkbox such as I agree: no group, its label is enough. Address or date parts: group with a short legend. Unrelated fields: do not wrap the whole form in one fieldset."></picture>

Radio buttons always need their question. Checkboxes and address parts get a group when they share one; a single checkbox does not.

[Light](diagrams/when-to-group-form-fields.webp) · [Dark](diagrams/when-to-group-form-fields-dark.webp)

### Menu Order and the Tab Key

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/menu-list-after-button-tab-order-dark.webp"><img src="diagrams/menu-list-after-button-tab-order.webp" width="760" alt="Where the menu list sits decides where Tab goes after opening it. When the list comes right after the button in the HTML, the next Tab lands on the first link. When the list sits at the end of the page, Tab goes through the whole page before reaching it."></picture>

Tab follows the HTML order, not the screen position. Put the menu list straight after its button so the first link is one Tab away.

[Light](diagrams/menu-list-after-button-tab-order.webp) · [Dark](diagrams/menu-list-after-button-tab-order-dark.webp)

## Testing

### The Parts of a Test

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/test-anatomy-arrange-act-assert-dark.webp"><img src="diagrams/test-anatomy-arrange-act-assert.webp" width="760" alt="A test taken apart. describe groups related tests, test names one behavior, the body arranges the inputs, acts by calling the code, and asserts with expect and a matcher. toBe compares primitives exactly, toEqual compares the contents of objects and arrays, and toThrow checks that code throws."></picture>

Every test has the same shape: a name for one behavior, then arrange, act and assert.

[Light](diagrams/test-anatomy-arrange-act-assert.webp) · [Dark](diagrams/test-anatomy-arrange-act-assert-dark.webp)

## Command Line

### The Parts of a Command

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/command-line-anatomy-pipe-redirect-dark.webp"><img src="diagrams/command-line-anatomy-pipe-redirect.webp" width="760" alt="One command line taken apart. grep is the command, -rn are options, &#x27;Heron&#x27; and sightings/ are arguments, the pipe sends grep output into sort, and the arrow redirects the final output into the file heron.txt instead of the screen."></picture>

A command line has a few kinds of parts. Once you can name them, long commands are much easier to read.

[Light](diagrams/command-line-anatomy-pipe-redirect.webp) · [Dark](diagrams/command-line-anatomy-pipe-redirect-dark.webp)

### What r, w and x Allow

<picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/rwx-on-files-and-folders-dark.webp"><img src="diagrams/rwx-on-files-and-folders.webp" width="760" alt="The same three letters mean different things on a file and on a folder. On a file, r reads its contents, w changes them and x runs it as a program. On a folder, r lists the names inside with ls, w creates, renames and deletes files in it, and x lets you enter it with cd and reach files by name."></picture>

On a folder, r lists names, w changes what is inside and x lets you go in. Write on a folder is the one that lets files be deleted.

[Light](diagrams/rwx-on-files-and-folders.webp) · [Dark](diagrams/rwx-on-files-and-folders-dark.webp)

## <img src="img/idea.svg" width="26" alt=""> Good to Know

- The files are WebP. PowerPoint, Keynote and Google Slides support differs by version, so if one won't open, save the picture as a PNG first.
- Browser support and search engine rules change. If you're teaching from one of these, check anything with a number in it against the official documentation.
- The password examples are real SHA-256 results, so you can work them out yourself and compare.

## <img src="img/flag.svg" width="26" alt=""> Spot a Mistake?

Open an issue and tell us which diagram and what's wrong. We'll fix it here and on the site.
