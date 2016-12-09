## Why we made KIF-Quick
### tldr; UI testing in Swift using BDD

We do write an integration functional tests for our iOS app using KIF framework. Why we choose KIF is better explained in this blog post by LinkedIn Engineering: [UI Automation: Keep it Functional – and Stable!](https://engineering.linkedin.com/blog/2016/01/ui-automation--keep-it-functional--and-stable-)

At the same time we are developing in Swift and write our unit tests in Swift. Actually we are using Quick and Nimble frameworks to help us with that. Quick is a behavior-driven development framework for Swift inspired by RSpec. See this blog post introducing Quick: [Unit Testing in Swift: A Quick Look at Quick](https://www.natashatherobot.com/unit-testing-in-swift-a-quick-look-at-quick/)

Using BDD specs for testing gives us better readable specifications with nested contexts. That's exactly what KIF-Quick enables for our user tests. UI tests benefit even more from BDD style then unit tests as our domain specific language is shared beyond the development. See this great article on [Behavior-driven development](https://en.wikipedia.org/wiki/Behavior-driven_development) on Wikipedia.