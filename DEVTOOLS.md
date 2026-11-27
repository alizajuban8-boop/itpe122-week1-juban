# Part B — Chrome DevTools Inspection

## B1. Elements Tab

The Elements tab shows the HTML structure of the website. I was able to see the html, head, and body tags. The head contains information about the webpage, while the body contains the visible content displayed on the browser.

![Elements Tab](screenshots/b1-elements.png)

## B2. Styles Tab

The Styles panel shows the CSS properties applied to the selected HTML element. I was able to see properties such as color, background, font size, margin, and padding. These styles control how the website looks.

![Styles Tab](screenshots/b2-styles.png)

## B3. Network Tab

The Network tab shows the files and resources requested by the website when it loads. It displays information such as the file name, status, type, size, and loading time. This helps us understand how the browser receives website resources from the server.

![Network Tab](screenshots/b3-network.png)

### Network Requests

| Name | Status | Type | Size | Time |
|---|---:|---|---:|---:|
| design-tokens.min.css?ver=7.1.5 | 200 | stylesheet | 2.1 kB | 109 ms |
| style.min.css?ver=7.1.5 | 200 | stylesheet | 18.0 kB | 182 ms |
| block-library-style.css | 200 | stylesheet | 1.7 kB | 107 ms |
| font-awesome.min.css?ver=7.9.11 | 200 | stylesheet | 24.9 kB | 193 ms |
| thepostgrid.min.css?ver=7.9.11 | 200 | stylesheet | 24.3 kB | 200 ms |
| wpgp-youtube-gallery-public.css?ver=2.4.2 | 200 | stylesheet | 0.6 kB | 166 ms |
| elementor-icons.min.css?ver=5.57.0 | 200 | stylesheet | 5.1 kB | 125 ms |
| frontend.min.css?ver=4.4.2 | 200 | stylesheet | 8.4 kB | 167 ms |

## Reflection

Through Chrome DevTools, I learned that a website is made up of HTML, CSS, and different resources loaded from a server. The Elements tab helped me understand the website's structure, while the Styles tab showed how CSS controls its appearance. The Network tab showed the files requested by the browser and their loading status, size, and time.

I also noticed that many CSS files were successfully loaded with status code 200. This helped me understand how different resources work together to display a complete website.