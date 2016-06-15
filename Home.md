ir-textarea is an open-source rich textarea replacement with optional plugins, based on Polymer 1.0+.

Makes use of custom elements for:
* providing super-powers to the content editor - the end user
* plugin architecture
* internal architecture 

*This is a work in progress, currently on its way to [alpha](https://github.com/IgorRubinovich/ir-textarea/milestones).*

### Why
- Online publishing is very different from print. This component is for web-based, interactive content, whereas most existing web text editors think in terms of print and static content. Sure we always could embed a video, but what about something like a stock ticker or a little live-generated crossword puzzle competition among simultaneous readers of an article based off its content? (well maybe this is not the most monetizable idea but give me a better one).
- No need to learn a particular markup or API to develop plugins or content elements - use the standard custom elements.
- No need to post-process a page do make static content alive (think a lightbox attached on page load vs a gallery component)
- Custom elements are *the* way to construct interfacecs

### Getting it
Steps to see it in action:

0. Make sure all of these are installed on your machine: the git client, nodejs and bower
1. Clone the `feat/ir-textarea-caret` branch, cd into `demo` directory and run `bower install`. Bower will ask you for a choice of Polymer version, but they are _all wrong_, so pick any. 
2. Run `bower uninstall polymer`
3. Run `bower install polymer`, picking the latest version this time.
4. Serve with your favorite static server, if you don't have any ready run `npm install simple-server`, then simply `simple-server`.
5. Browse to localhost:[port]

### Docs
* Development
    * [[Definitions|Definitions]]
    * [[Architecture overview]]
    * [[Components|Components]]
    * [[Algorithms|Algorithms]]

* [[Usage||Usage]]

### Contribute
You are welcome to join the development, see the list of [open issues](https://github.com/IgorRubinovich/ir-textarea/milestones) or create a new one.

