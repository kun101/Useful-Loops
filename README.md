# Useful Loops
A list of useful and experimental loops outside the defaults provided by Stitch Loop along with some tips to make the most out of Stitch Loop.

## Index

- [General Website SEO & GEO](#general-website-seo--geo)
- [Content Based SEO & GEO](#content-based-seo--geo)
- [Competitor Parity](#competitor-parity)
- [Activation & Onboarding](#activation--onboarding)
- [Blackhat Testing](#blackhat-testing)
- [Customer Feedback](#customer-feedback)
- [AI Cost Optimization](#ai-cost-optimization)

## General Website SEO & GEO
> Improve search rankings with SEO and GEO. Also, establish \<brand> as a top-tier authority in \<target_market> through off-site SEO and strategic partnerships.

Best Practices:
- Use with improve system performance default loop
- Add latest GSC, GA or other analytics data to Loop files, I use a custom pipeline to keep sending files to my workspace context

---

## Content Based SEO & GEO
> Improve our SEO and GEO using data from our \<custom> Social connector.

Best Practices:
- I have a social posting pipeline setup with Buffer/Zernio which helps me consolidate data into a common dashboard and then expose a custom MCP to Loop which helps query data from my connector, this also sends blog performance data.
- I also have linked the Sanity CMS connector which helps with this.

---

## Competitor Parity
> Default Loop

Best Practices:
- The only trick with this one is to find and place all your competitor links directly in the “Links” section in your workspace context. Naming the link with “Competitor” works much better for providing context to your loops. For ex: Nike (Competitor)

---

## Activation & Onboarding
> [not exact, send a prompt like this to the create loop section] How can we reduce onboarding friction, accelerate user activation, and encourage habitual product usage to improve retention and free-to-paid conversions without intrusive or restrictive onboarding mechanisms?

Best Practices:
- Connect your app analytics connected since that will end up being really really helpful. For ex: PostHog, Amplitude etc. You could set up a custom pipeline to get data from Google Analytics daily too but that would take a bit more time.

---

## Blackhat Testing
> Create a 1:1 mock replica of all our services, including databases and hosting, using our existing configurations and mock data. Then run full-scale cybersecurity and stress tests to see what could bring those services down or cause data to leak. Keep doing this and report what you find and how to fix it so we can close gaps in our infrastructure.

---

## Customer Feedback
> Continuously analyze call recording transcripts and uploaded workspace context files to uncover recurring pain points, onboarding friction, and workflow bottlenecks across our software. Scope covers extracting validated product signals around <desired_features> while excluding one-off support escalations or speculative changes unsubstantiated by recorded conversations. Grounding prioritization in direct feedback accelerates adoption, improves daily usage, and strengthens retention and plan upgrades across <target_user>.

Best Practices:
- To get the most out of such feedback, make use of the Stitch CLI or SDK, and ask your agents to build custom pipelines to send written user feedback to your workspace. For example, I have a drive folder setup with customer feedback transcripts, which are uploaded to my workspace context as files every hour using Google Apps Script. Loop will start picking up your user requirements very well and send you suggestions accordingly.

---

## AI Cost Optimization
> I want you to deeply analyze AI costs across all pricing plans for this product and figure out where we could lose money and under what conditions. Use any cost analysis, billing data, or configuration I provide as a starting point. Independently verify provider pricing, how usage is billed, which models the product actually uses, and what each plan includes. Use the product’s billing currency and relevant provider regions, and clearly label any assumptions.
> Fully understand how each AI feature is used. Depending on the product, this could include speech-to-text, text-to-action, AI form filling, document extraction, or other workflows. Find where we can cut costs through smaller models, alternative providers, or changes to how we route and process requests. Preserve the features users rely on. If a slight drop in quality could unlock substantial savings, quantify the trade-off and explain where it would be acceptable.
> Show current and proposed monthly AI costs per customer for every plan under light, typical, and heavy usage. Estimate how each change would affect margins, when each paid plan starts losing money, and how different mixes of free and paid customers affect profitability at scale. Include the effects of usage limits, retries, fallback models, and other variable costs where relevant. Show AI-only costs separately from overall contribution margin wherever the data allows.
> Return a maximum of 6 insights. Prioritize the biggest risks and savings opportunities, quantify the expected impact, and explain what evidence supports each recommendation.

Best Practices:
- For this, ask your agent to create a detailed cost sheet of where your product uses AI, how much does it cost you. Then export that to a file and attach that to your workspace context as a file. This will allow the above Loop to give you highly accurate cost cutting measures.

---

## Protect From Latest Vulnerabilities
> Protect our website from the latest CVE vulnerabilities by referring to the context URLs in this workspace. Refer to the CVE Feeds and GitHub Security Advisory URLs and any other relevant URLs. Analyze our codebase if they are prone to any such vulnerabilities and help protect against them.

Best Practices:
- Add this as a URL in your workspace context's links section https://github.com/advisories
- Stitch Loop will start surfacing vulnerabilities from pages like these in your suggestion evidence and give you grounded suggestions for fixing any vulnerability relevant to your product.