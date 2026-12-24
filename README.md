# Coming Soon Template

A simple "coming soon" page to put up while your real site is being built. It's plain HTML, CSS and JavaScript, with
nothing to install.

If you know your launch date, the page counts down to it. If you don't, it just says "Launching soon."

| With a launch date | Without a date |
| --- | --- |
| ![The page counting down the days, hours, minutes and seconds to the launch](images/coming-soon-countdown-desktop.png) | ![The page saying "Launching soon." with no date](images/coming-soon-no-date-desktop.png) |

It looks right on phones too:

<p>
  <img src="images/coming-soon-countdown-phone.png" alt="The countdown on a phone" width="240">
  <img src="images/coming-soon-no-date-phone.png" alt="The page without a date on a phone" width="240">
</p>

The page turns dark when the visitor's device is in dark mode. It also works with JavaScript switched off: visitors
then see the launch date as plain text instead of a countdown.

## Getting started

Open `index.html` and make three changes:

1. Replace `[YOUR NAME]` in all three places: the page title, the `description` that search engines and link previews
   show, and the heading.
2. Replace `hello@yourdomain.com` with your own email address, both in the `mailto:` link and in the text that visitors
   see.
3. Decide whether you want a countdown.
   - To keep "Launching soon.", leave the line as it is now:
     `<span id="launch">soon</span>`.
   - To count down, replace that `span` with a `time` element that has the launch time in `datetime` and the date, as
     you want it shown, between the tags:
     `<time id="launch" datetime="2027-03-01T09:00:00+01:00">1 March 2027</time>`.
     Keep the time zone (`+01:00` here) in `datetime`, because without it the browser reads a time as the visitor's
     local time and a date alone as midnight UTC.
     Once that time has passed, the page says "Almost there — check back shortly."

To change the colours, edit the variables at the top of `style.css`. They have a light and a dark set.

## Publishing

The site is just three files, so any static host will do. For GitHub Pages, push the files to a repository and pick
the branch under Settings → Pages. If you use your own domain, add a `CNAME` file.

## Licence

MIT. See [LICENSE](LICENSE).
