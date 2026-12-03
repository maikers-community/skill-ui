# Interface copy

The wording in the interface is part of the design. A button labelled "Submit request for participation" undoes everything the layout is trying to say.

## The test

> Would you say this sentence like that at a meetup? If not, rewrite it.

## How we sound

**Informal.** German always uses *du*, including with companies — "Für dein Unternehmen", not "Für Ihr Unternehmen". English uses "you", friendly and direct. The only exception is legal text: imprint, terms, privacy policy.

**Benefit first.** Say what the person gets, not what we provide.

| Instead of | Better |
|---|---|
| We offer recruiting services | Meet candidates in person |
| Take advantage of our sponsorship packages | Host a meetup at your office or sponsor an event |
| We are a leading platform for AI innovation | Munich's AI community. For your company. |
| Revolutionise your business with AI | Implement AI with the experts you meet here in person |

**Concrete.** Numbers, names, places. "40+ Contributing Companies", not "many partners". "Hosts like Celonis, JetBrains, Google Cloud", not "leading enterprises".

**Short sentences.** Active verbs. No buzzword chains.

## Bilingual

**Every user-facing string exists in German and English.** That is the rule. How you store the pair — a helper, JSON files, your framework's i18n — is your project's decision; nothing about the brand depends on the mechanism.

One approach that works well is to write the pair inline, with no translation file and no key:

```tsx
L("Veröffentlicht", "Published")   // L(de, en) — a two-argument helper
```

That suits short copy that lives next to the markup. A larger site may prefer message files. Either is fine; shipping a single-language label is not.

**German is the default.** The audience is Munich. English is reached through the switch (`.lang` in the header), never the other way round, and `<html lang>` follows the active language.

### Without a framework

For a static page, carry both strings on the element and swap them.

**One rule decides whether this works: `data-de` goes only on an element with no element children.** The swap sets `textContent`, which replaces everything inside — put it on the `<h1>` of the hero pattern and the `<em class="grad">` inside it is gone on the first click. Wrap each run of text in its own `<span>` instead:

```html
<!-- the span protects the em beside it -->
<h1>
  <span data-de="Münchens KI-Community."
        data-en="Munich's AI community.">Münchens KI-Community.</span>
  <em class="grad" data-de="Für dein Unternehmen."
      data-en="For your company.">Für dein Unternehmen.</em>
</h1>

<!-- attributes that are also text -->
<input class="inp" data-de-ph="Deine E-Mail" data-en-ph="Your email"
       placeholder="Deine E-Mail">
<img src="/brand/logo-hell.png" data-de-at="AI Impact Network"
     data-en-at="AI Impact Network" alt="AI Impact Network">

<span class="lang">
  <a class="on" href="#" data-lang="de">DE</a><a href="#" data-lang="en">EN</a>
</span>
```

```js
// data-de-ph / data-en-ph -> placeholder, -al -> aria-label, -at -> alt,
// -ti -> title, -ct -> content (meta). Add your own the same way.
const ATTRS = { ph: "placeholder", al: "aria-label", at: "alt", ti: "title", ct: "content" };

function setLang(l) {
  document.documentElement.lang = l;

  document.querySelectorAll("[data-de]").forEach(el => {
    el.textContent = el.dataset[l];
  });

  for (const [k, attr] of Object.entries(ATTRS)) {
    const key = l + k[0].toUpperCase() + k.slice(1);   // "de" + "Ph"
    document.querySelectorAll(`[data-de-${k}]`).forEach(el => {
      el.setAttribute(attr, el.dataset[key]);
    });
  }

  document.querySelectorAll(".lang [data-lang]").forEach(a =>
    a.classList.toggle("on", a.dataset.lang === l));
}
```

Write the German into the element as well as into `data-de`, so the page is correct before the script runs and for anyone with JavaScript off. Do not forget `<meta name="description">` and `<title>` — they need the same treatment, through `data-de-ct` on the meta tag or a server render.

This is a fallback for single-file pages. Anything with a server should render the right language instead of swapping it in the browser.

Two rules that are easy to get wrong whichever mechanism you use:

1. **The English is written in its own right.** It is not the German run through a translator. "Jetzt Ticket sichern" becomes "Get your ticket", not "Secure your ticket now".
2. **German says KI, English says AI.** "KI-Community" and "AI community" — never "AI-Community" in German prose.

### Fixed terms

These stay as they are in both languages:

- AI Impact Network
- Contributing Companies
- Meetup
- Speaker

The claim is English in both languages: **Show up. Skill up. Scale up.**

## Buttons and labels

A button says what happens, in two or three words, from the user's side.

| Instead of | Better |
|---|---|
| Submit | Save · Send · Book ticket |
| Click here | Find talent · See past events |
| OK | Got it · Delete event |

Destructive buttons name the thing: "Delete event", not "Delete". A person confirming at speed should not have to remember what they clicked.

## Errors and empty states

An error says what went wrong and what to do next. It does not apologise and it does not blame.

| Instead of | Better |
|---|---|
| Invalid input | Enter an email address, for example name@firma.de |
| An error occurred | The code has expired. Request a new one. |
| No results | No events published yet. **[Create an event]** |

## The approved figures

Use only these, and only where they carry weight:

| Figure | Label (DE / EN) |
|---|---|
| 5,500+ | Mitglieder / Members |
| 40+ | Contributing Companies |
| 70+ | Events |
| 100+ | Expertenvorträge / Expert talks |

Accurate as of **19 Oct 2026**. Never invent or round a community figure, and if a number is central to a page, confirm it is still current before shipping.

German writes 5.500+, English writes 5,500+.

## The promise

The one sentence the whole site is built to support:

> At our events you meet the people building AI in Munich in person.

If a piece of copy does not help someone believe that, it is probably not needed.
