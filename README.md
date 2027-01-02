# Awesome Browser Automation

A curated list of awesome browser automation tools and resources.

Browser automation is the act of executing actions automatically in a web browser for testing, [web scraping](https://en.wikipedia.org/wiki/Web_scraping) or to perform repetitive tasks faster. Specialized software is usually required to do this. This software may control an external browser or be a browser itself.


## Contents

* [Tools](#tools)
  * [AI](#ai)
  * [Related tools](#related-tools)
* [Articles](#articles)
* [Resources](#resources)

## Tools
 
* [Axiom](https://axiom.ai) - No code browser automation tool, like Zapier.
* [Browserflow](https://browserflow.app) - Chrome extension to automate your local browser or in the cloud.
* [Capybara](https://github.com/teamcapybara/capybara) - Driver-agnostic tool and DSL to write automation tests in Ruby.
* [Chromedp](https://github.com/chromedp/chromedp) - Browser automation through Chrome DevTools Protocol fully implemented in Go.
* [Codeception](https://github.com/codeception/codeception) - PHP end-to-end testing with BDD style.
* [CodeceptJS](https://github.com/Codeception/CodeceptJS) - BDD style tests with support for multiple headless browsers.
* [Cypress](https://www.cypress.io) - E2E testing for JavaScript through a browser.
* [Endtest](https://endtest.io) - Cloud-based codeless automated testing.
* [Erik](https://github.com/phimage/Erik) - Headless browser for functional tests in Swift, based on WebKit and [Kanna](https://github.com/tid-kijyun/Kanna).
* [Katalon Recorder](https://chrome.google.com/webstore/detail/katalon-recorder-selenium/ljdobmomdgdljniojadhoplhkpialdid) - A solution to kick-start test automation for small companies & start-ups.
* [Mechanize](https://mechanize.readthedocs.io/en/latest) - Programmatic web browser emulation in Python.
* [QAWolf](https://docs.qawolf.com) - Create Puppeteer tests by recording actions.
* [PhantomBuster](https://phantombuster.com) - Automate web scraping and actions without coding.
* [PhantomJS](https://github.com/ariya/phantomjs) - Headless browser for Node.js.
* [Playwright](https://github.com/microsoft/playwright) - Cross-browser web automation platform for Node.js.
  * [Clearcote](https://github.com/clearcotelabs/clearcote-browser) - Drop-in Playwright and Puppeteer launcher for a stealth Chromium build with its fingerprint protection patched into the engine.
  * [invisible-playwright](https://github.com/feder-cr/invisible_playwright) - Drop-in Playwright wrapper that launches a stealth-patched Firefox 150 binary instead of vanilla Firefox.
* [Puppeteer](https://github.com/GoogleChrome/puppeteer) - High level API in Node.js to control Chrome.
  * [Browserless](https://browserless.js.org) - Complementary library for Puppeteer with sensible defaults, adblocker and pooling.
  * [Puppeteer-Extra](https://github.com/berstend/puppeteer-extra/tree/master/packages/puppeteer-extra) - Plugin support for Puppeteer and several plugins including reCAPTCHA and adblocker.
  * [Headless Recorder](https://www.checklyhq.com/docs/headless-recorder) - Chrome extension that records your browser interactions and generates a Puppeteer or Playwright script.
  * [Pyppeteer](https://github.com/miyakogi/pyppeteer) - Unofficial port of Puppeteer to Python.
* [Puppetflow](https://github.com/puppetflow/puppetflow) - Self-hosted Puppeteer platform for building, scheduling, and monitoring browser automation workflows.
* [Selenium](https://www.seleniumhq.org) - Suite to automate multiple browsers in different platforms.
  * [PHP-Webdriver](https://github.com/php-webdriver/php-webdriver) - PHP Client for Selenium/WebDriver.
* [SimpleBrowser](https://github.com/SimpleBrowserDotNet/SimpleBrowser) - Browser automation engine build on .NET.
* [Splinter](https://splinter.readthedocs.io/en/latest/index.html) - Python abstraction of existing browser automation tools with a high-level API for testing.
* [TestCafe](https://devexpress.github.io/testcafe) - Full end-to-end testing environment supporting multiple browsers.
* [Watir](http://watir.com) - Ruby library for automating tests powered by Selenium.
* [WebdriverIO](http://webdriver.io) - WebDriver bindings to Node.js that lets you control a browser.
* [WebParsy](https://github.com/joseconstela/webparsy) - Web scraping library and CLI using Puppeteer and YAML.
* [Wendigo](https://github.com/angrykoala/wendigo) - Test-oriented automation tool built on top of Puppeteer.

### AI

* [Agent Browser](https://github.com/vercel-labs/agent-browser) - Fast browser automation CLI for AI agents with semantic snapshots, session persistence, and MCP support.
* [Alumnium](https://alumnium.ai) - Open-source AI-powered test automation library on top of Playwright/Selenium.
* [bdg](https://github.com/szymdzum/browser-debugger-cli) - Command line tool for coding agents to drive and debug Chrome over the DevTools Protocol, with commands for the DOM, network and console.
* [BrowserBook](https://browserbook.com) - AI-powered browser automation IDE with inline browser & coding agent built on top of Playwright.
* [Browser-Use](https://github.com/browser-use/browser-use) - Python library and service to automate browsing using AI agents and Chrome DevTools Protocol.
* [Clawbrowser](https://github.com/clawbrowser/clawbrowser) - Managed Chromium runtime for AI agents with isolated profiles, built-in fingerprint and proxy management, exposed over CDP for Playwright and Puppeteer.
* [Driftstack](https://driftstack.io/?utm_source=awesome-browser-automation&utm_medium=listing) - Cloud iPhone Safari (Apple WebKit) sessions across 17 iPhone models with per-profile SOCKS5 proxies, REST API, Python/TypeScript/Go SDKs, and hosted MCP server.
* [e2e](https://github.com/e2e-inc/e2e) - End-to-end testing framework with a Playwright browser engine, natural-language agent steps, and replay of verified actions.
* [Firecrawl](https://docs.firecrawl.dev/features/browser) - Browser sandbox for AI agents to interact with live pages using prompts or Playwright code, with no local setup.
* [Libretto](https://github.com/saffron-health/libretto) - Open-source Playwright-based toolkit and CLI for coding agents to inspect pages, capture network traffic, record actions, and generate automation scripts.
* [Nanobrowser](https://github.com/nanobrowser/nanobrowser) - Open-source Chrome/Edge extension that runs AI agents in your own browser to automate web tasks.
* [onUI](https://github.com/onllm-dev/onUI) - Browser extension and MCP server for annotation-first UI pair programming with AI agents.
* [OpenAdapt](https://github.com/OpenAdaptAI/OpenAdapt) - Open-source verified browser and desktop automation engine with independent post-action read-back, drift halting, and signed Ed25519 DSSE receipts.
* [Openwork](https://github.com/accomplish-ai/openwork) - MIT-licensed, open alternative to Anthropic's Cowork. Supports multiple LLM providers for launching computer-use agents to automate browser workflows.
* [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Provides browser automation capabilities using [Playwright](https://github.com/microsoft/playwright)
* [Skyvern](https://github.com/Skyvern-AI/Skyvern) - Use prompts + AI to automate actions in the browser.
* [Steel Browser](https://github.com/steel-dev/steel-browser) - Open-source browser sandbox and API for AI agents with session-backed automation, screenshots, PDFs, and anti-bot tooling.
* [Webcmd](https://github.com/agentrhq/webcmd) - CLI that learns a site's navigation once and compiles it into reusable deterministic commands for AI agents.
* [CamoFox Browser](https://github.com/jo-inc/camofox-browser) - Stealth headless browser for AI agents built on a Firefox fork with C++ fingerprint spoofing to bypass Cloudflare, Akamai, and bot detection.

### Related tools

* [Buglesstack](https://buglesstack.com/) - Debugging platform for browser automation tools.
* [Cheerio](https://github.com/cheeriojs/cheerio) - jQuery implementation in Node.js for DOM emulation.
* [jsdom](https://github.com/jsdom/jsdom) - DOM implementation in Node.js to emulate real browsers.
* [Node-crawler](https://github.com/bda-research/node-crawler) - Web Crawler/Spider for Node.js using server-side DOM.
* [Postman](https://www.getpostman.com) - API requests and development tool with automation options.
* [Spider](https://github.com/spider-rs/spider) - Web crawler and scraper in Rust that runs over HTTP and launches headless Chrome only on pages that need JavaScript.
* [X-Ray](https://github.com/matthewmueller/x-ray) - Web Scraper with composable API and extra drivers.

## Articles

* [Cucumber Browser Automation](https://cucumber.io/docs/guides/browser-automation) - Guide for [BDD](https://en.wikipedia.org/wiki/Behavior-driven_development) testing using Selenium with Cucumber.
* [Guide to Web Automation](https://hackernoon.com/guide-to-web-automation-889557804453) - Guide covering different tools and techniques for web automation.
* [Martin Fowler - PageObject](https://martinfowler.com/bliki/PageObject.html) - An article describing the basic concepts of page object pattern.
* [Modern Web Automation With Python and Selenium](https://realpython.com/modern-web-automation-with-python-and-selenium) - Tutorial for getting started with Selenium in Python.

## Resources

* [Awesome Selenium](https://github.com/christian-bromann/awesome-selenium#readme) - Curated list of Selenium resources and related tools.
* [Awesome Web Scraping](https://github.com/lorien/awesome-web-scraping) - Comprehensive list of tools, programming libraries and web services used in web scraping.
* [HeadlessBrowsers](https://github.com/dhamaniasad/HeadlessBrowsers) - Detailed list of multiple headless browsers.
* [WebDriver Specification](https://www.w3.org/TR/webdriver1) - Standard definition of agents to control a browser.
