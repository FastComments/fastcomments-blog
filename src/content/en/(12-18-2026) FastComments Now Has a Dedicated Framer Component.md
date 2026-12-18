[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments Now Has a Dedicated Framer Component[/postlink]

{{#unless isPost}}
FastComments is now a free component on the Framer Marketplace. Drop it on a page or a CMS template, set your Tenant ID in the properties panel, and publish. The component sizes to the comment thread, and there is no code to paste.
{{/unless}}

{{#isPost}}

### What's New

FastComments now has a native Framer code component for adding comments to a Framer site. It's called `FastComments`,
and it's listed as a free component on the <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>. You add it
to your project, drop it on a page, and configure it from the properties panel. No code needed.

Before this, installing FastComments on a Framer site meant pasting an HTML snippet into an Embed block. Framer's Embed
block has a fixed height and does not auto-resize, which is why our old guide recommended the Streaming Chat widget,
since it is fixed height too. The component sizes to the comment thread instead.

### Getting Started

1. Open <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments on the Framer Marketplace</a> and add it to your project. You can also copy its component URL and paste it on the canvas.
2. Drop the component on a page, or on a CMS collection page template so every article or CMS item gets its own thread automatically.
3. Set **Tenant ID** in the properties panel. You can find yours <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">here</a>.
4. Add your site's domain to your account <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">here</a>.
5. Publish.

The canvas in the Framer editor shows a static placeholder. The live widget runs in Preview and on the published site,
so that is where to check your work.

### The Properties Panel

Everything is set from the properties panel:

- **Tenant ID**: your FastComments tenant ID.
- **Widget**: Comments or Streaming Chat.
- **Thread**: Per Page, which uses the page path, or Custom ID, which adds a **Thread ID** field.
- **Region**: US or EU. EU stores your data in the EU.
- **Dark BG**: switches the widget to light text, for dark sections.
- **Locale**: for example `de_de`.

### What You Get

Comments update live, without a page refresh. AI first-pass moderation holds spam and abuse in a short review queue.
There are no ads, and we don't sell audience data. Plans start at $0.99/month.

### Documentation

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">The Framer installation guide</a>
covers the setup. The component source is open under the MIT license on
<a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>.

### Try It

There's a <a href="https://sociable-yucca-405238.framer.app/" target="_blank">live example</a> on a published Framer
site, if you want to see it working before you install anything.

### In Conclusion

If your site is built with Framer, add the component from the Marketplace, set your Tenant ID, and publish. As always,
let us know below if you run into anything.

Cheers!

{{/isPost}}
