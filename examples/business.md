# Example: Business

## Input (ordinary language)

> Make a website for my business.

## Analysis

- **Objective:** create a website for the user's business
- **Known:** the user has a business; wants a website
- **Missing (high impact):** type of business, purpose of the site (inform, sell, book), audience, content available, technical skill, budget, hosting, whether the user wants code, a design, or a plan
- **Not assumed:** industry, brand, colours, e-commerce, platform

## Clarifying questions (asked first)

1. What does the business do, and who are its customers?
2. What should the website achieve (show information, sell online, take bookings, collect enquiries)?
3. What do you want delivered: a content and design plan, ready-to-use code, or instructions for a website builder?
4. Do you already have a logo, text, or images?

Reply "decide for me" to leave any item open.

## Generated prompt (assuming answers: small local service business, wants enquiries, wants code)

```
Objective:
Create a simple website that helps visitors learn about my business and send me enquiries.

Context:
- Business type and services: [BUSINESS DESCRIPTION: provide]
- Target customers: [AUDIENCE: provide]
- Existing logo, text, or images: [PROVIDE OR STATE NONE]

Requirements:
- A clear home page, a services section, an about section, and a contact form or contact details.
- Any further design or feature preferences: [PROVIDE OR LEAVE OPEN]

Execution instructions:
1. First, ask me for anything needed in the placeholders above.
2. Propose the page structure and wait for my approval.
3. Then produce the website.

Technical constraints:
- Before building, propose a technical approach, explain why, and ask me to confirm.
- Do not claim the contact form will send email unless you also explain what backend or service is needed.

Deliverables:
- Page structure outline
- Complete code, one block per file
- Instructions for previewing the site and publishing it
- A list of items I must supply or decide

Error and uncertainty handling:
Do not invent business details, testimonials, prices, or legal text. Mark every unknown as a placeholder.
```

## Why this prompt is built this way

- Keeps business details as placeholders the user must fill in, rather than fabricating them.
- Warns against claiming a form works without a backend, a common false assumption.
- Adds an approval checkpoint so the structure is agreed before code is written.
