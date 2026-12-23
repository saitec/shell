# The backend

**Nothing on this page is built.** In 0.1 a shell lives in one browser. This is a proposal to argue with.

## What it has to do

1. Let two people open the same shell and see the same thing.
2. Keep every yes, no and reason, for good.
3. Bring in real work and real numbers.
4. Tie each result back to the outcome it was meant to move.

## The shape

```mermaid
flowchart TB
  subgraph People
    B[Brand team]
    C[Company team]
    S[Shoppers, later]
  end
  B --> SH[The brand's shell]
  C --> SH
  S -.-> SF[Storefront, later]
  SH --> API[Shell backend]
  SF -.-> API
  API --> ST[(Shells, work, decisions, rules)]
  API --> H[Harness: plugin and MCP]
  H --> W[Warehouse]
  API --> A[Ad accounts]
  API --> SP[Shopify]
```

## What it keeps

| Thing | Why |
| --- | --- |
| **Brand** | Who owns the shell, and who may open it |
| **Shell** | The look, words, screens and settings, with every version |
| **Outcome** | The problem, the number, where it started and the goal |
| **Work** | Each piece, its versions, and whose turn it is |
| **Decision** | A yes or a no, who said it, when and why |
| **Rule** | What was learned, and the decision it came from |
| **Result** | A real number, where it came from, and which work it belongs to |

Decisions are only ever added, never changed. They are the story of the brand, and the thing worth learning from.

## Mapping work to outcomes

Every piece of work belongs to one outcome. Every result points at a piece of work. So the shell can say "this picture went live on Tuesday, and add to cart moved after it".

It should say **after**, not **because**. Only a proper test can say because.

## Connections, in order

1. **One real source for one company.** Either ad numbers for Crafeed or picture batches for KTLG.
2. **The warehouse**, so rules learned in a shell reach every agent the brand uses.
3. **Shopify, reading only.** Products, stock and orders, for the internal shell.
4. **Shopify, for shoppers.** Products, cart and checkout for a storefront. Shopify keeps handling payment.

## Safety

- A brand sees only its own shell. Test this before the second brand joins.
- Keys stay on the server, never in the page.
- Ask each connection for the least access that works. Start with reading only.
- Going live, spending money or changing a store always needs a person to say yes.
- Customer names and answers are private. Show groups by default.
