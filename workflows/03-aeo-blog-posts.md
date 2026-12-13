# 03. Answer engine blog posts

People now ask questions of AI assistants as well as search engines. A post that answers one question clearly, and is marked up so machines can read it, has a better chance of being quoted by both. I call this answer engine optimization (AEO).

## The structure of every post

1. **A direct answer at the top.** Two or three sentences that answer the title question outright.
2. **Question-style H2 headings.** Each section answers one follow-up question a reader would ask.
3. **Specific, sourced facts.** Manufacturer manuals, government pages, regulators and named trade sources. Nothing unverified.
4. **Local detail where it is true.** Cities, climate and conditions the business actually serves.
5. **Internal links** to the product or service pages the post supports, behind descriptive labels.
6. **An FAQ of four to six questions** at the end.
7. **FAQPage schema** in JSON-LD that matches the visible FAQ word for word.
8. **A meta title and description,** and alt text on every image.
9. **At least one real featured photo:** the client's own job photos, the manufacturer's product photos with permission, or free commercial-use stock. Bright, high-contrast and specific to the post.

## Workflow: from topic plan to published post

1. **Find the questions.** Search Console queries, Semrush keyword research and the questions customers already ask the business.
2. **Check the competition.** Read the top-ranking competitor pages for each question and note what they miss.
3. **Write a topic plan:** working title, target question, search intent, product link, sources and status. Avoid topics the site already covers, and link to those posts instead.
4. **Draft** with the structure above. Anything that cannot be verified is marked "to confirm".
5. **Proofread twice** for spelling, house style and contradictions with the rest of the site, such as prices, warranty terms or service areas.
6. **Approval,** then publish, then share on the client's own social channels through the scheduler.
7. **Keep URLs stable.** Once a post has been shared, its address never changes.

## Example: FAQPage schema

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "[Question exactly as it appears on the page]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[Answer exactly as it appears on the page]"
      }
    }
  ]
}
</script>
```

## Published examples

The basement and foundation series on the [Wise Cracks blog](https://wisecracks.com/blog/) follows this structure, for example "Why Is My Basement Leaking After Heavy Rain?" and "Are Foundation Cracks Always a Sign of a Serious Problem?"
