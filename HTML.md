HTML, or Hypertext Markup Language, is the format for describing the content and structure of a web page.  At least in theory.  Over time, it has haphazardly gained all sorts of syntax to govern the appearance of the web page (fonts, colors, and so on) that should probably be specified in CSS (Cascading Style Sheets) instead.  When writing an web page from scratch, it's still common to use the appearance functionality; when it does the trick, it's often more convenient than CSS for relatively simple web sites.

Before diving into HTML syntax, it's useful to understand some of its history, so the design choices (or lack thereof) are a bit clearer.  The world-wide web was [created by Tim Berners-Lee at CERN in 1989](https://home.cern/science/computing/birth-web).  CERN does high particle physics research, which produces reams of data, and therefore reams of documentation.  The idea was to share this data within the academic community, and make it easy to navigate via hyperlinks.  At the time, the internet was strictly academic (commercial use was forbidden until 1994), and strictly text-based.  The first web browser looked like this:

<a href="https://cds.cern.ch/images/CERN-HOMEWEB-PHO-2019-004-1"><img src="https://cds.cern.ch/images/CERN-HOMEWEB-PHO-2019-004-1/file?size=large" width=50%></a>

See the little numbers interspersed through the text (e.g. [8])?  Those are hyperlinks; type the number to follow them.  Needless to say, there wasn't much formatting you could do in a text browser: give the document a title, specify paragraphs and line breaks, and indicate that some text should be emphasized in a couple of different ways.  Most terminals supported bold and underline, but variations existed, so it made sense to indicate text should be emphasized, but not *how* it should be emphasized.  A simple document might look something like this:

```html
<head>
  <title>Sample Web Page</title>
</head>
<body>
  Here is some text, followed by a paragraph break.<p>

  Here is some <em>emphasized text</em> and some <strong>strong text</strong>.
  On a text-based web browser, these would typically show up as underlined and bold-face text;
  on later graphical browsers they would typically show up as italic and bold-face.
  Good luck getting underlined text on early graphical browsers!
</body>
```

The basic structure of HTML is still the same: it's just a plain text file that contains tags (the things between &lt;&gt; characters) to specify structure and formatting.  In most cases, an opening tag has a corresponding closing tag that begins with a `/` (e.g. `<head>` and `</head>`).  Here's a list of the tags in the previous example, and what each of them means:

* `<head>...</head>`: This section specifies the "header" of a web page, as opposed to the content of it.  You should always have a `head` section, and it should always contain a `title` tag, since that title will show up in the browser's title bar.  It's also common to add tags to the header that direct the browser which CSS and javascript files to load and use.  Web browser load all the files referenced in the `head` section *before* trying to display the content in the `body` section, so specifying CSS and javascript files in the `head` ensures they are ready to go when the browser tries to display the page.  Most of the time this is a good thing.
* `<title>...</title>`: This is the title of your web page.  It shows up in your browser's title bar or tab bar, and in search results.  It does *not* show up on the web page itself.
* `<body>...</body>`: The content of your web page goes between the `body` tags.
* `<p>`
* `<em>...</em>`: Text between `em` tags should be emphasized in a manner appropriate to your web browser.  Usually as underlining in text-based browsers and italics in graphical browsers.  (Text terminal typically didn't support italics.)  This is a prime example of HTML's goal of specific *structure* rather than appearance.  You specify that some text should be emphasized, but the browser decides *how* to emphasize it.  That's obviously not how modern web sites work.  See the storm clouds on the horizon?
* `<strong>...</strong>`: Text between `strong` tags should be emphasized in a manner appropriate to your web browser, but different from `em` tags.  Browsers typically display this as bold-face.