Every Google Season of Docs project begins with a [project idea](https://developers.google.com/season-of-docs/docs/project-ideas), which is a publicly visible page that serves as an overview of your documentation project. A good project idea includes:

* A statement of the problem your project needs to solve (“users on Windows don’t have clear guidance of how to install our project”).
* The documentation that might solve this problem (“We want to create a quickstart doc and installation guide for Windows users”).
* How you’ll measure the success of your documentation (“With a good quickstart, we expect to see 50% fewer issues opened about Windows installation problems.”).
* What skills your technical writer would need (break down into “must have” and “nice to have” categories. “Must have: access Windows machine to test instructions”).
* What volunteer help is needed from community members (“need help onboarding technical writers to our discussion groups”) and links to where the community can discuss the proposal.)
* Most importantly, include a way for interested technical writers to reach you and ask questions!

The following ideas are for [GSoD 2023](https://opensource.googleblog.com/2023/01/announcing-google-season-of-docs-2023.html).

***

## Ruby Interpreter (MRI)

### Project Idea: Create a quickstart doc and detailed ruby installation guide for Windows users

**Problem**

Users on Windows don’t have clear guidance of how to install Ruby. We want to create a quickstart doc and installation guide for Windows users.

Ruby adaptation from windows users is falling ever more behind as it is harder to install ruby on windows OS. Googling 'percent of windows vs other operating systems' and it shows windows has a share of 76%. Ceding that users to python and other programming languages has to be one of the reasons python continues get more market share from Ruby. With better documentation, installing ruby on windows can be made much easier for newcomers.

New comers aren't able to find the setup information they need to install and get started with ruby on windows. Some processes (such as installing ruby on windows using vcpkg) aren't well documented.

**Hints on where to start**

* https://github.com/ruby/ruby/blob/master/doc/windows.md
* Convert unofficial documentation from Japanese which uses vcpkg - https://gist.github.com/unak/54d68e1b7b96864457c116123a75eace
* https://rubyinstaller.org/
* https://www.hanselman.com/blog/ruby-on-rails-on-windows-is-not-just-possible-its-fabulous-using-wsl2-and-vs-code
* https://bugs.ruby-lang.org/projects/ruby-master/activity?from=2023-01-10

**What is the expected outcome at the end of GSoD 2023?** <a id="expectation"></a>

The technical writer should produce multiple guides on how to setup all the tools necessary and instal Ruby on windows so that even a noob can follow along easily. There are various ways of installing ruby on windows using:

1. mswin, VC++, nmake, vcpkg etc
1. mingw-ucrt, mingw-msvcrt
1. rubyinstaller, msys2
1. wsl2
1. others

**How would we measure success?**

* With a good quickstart, we expect to see more adoption of Ruby from windows users.
* Increase in the number of new users from windows OS
* Increase in the number of new non-code contributors (by making it easier to contribute to docs or tests)
* Decrease in the number of issues raised with installing ruby on windows

**What skills would a technical writer need to work on this project?**

* **Must have**: Familiarity with GitHub (or willingness to work through GitHub tutorials)
* **Must have**: Access to Windows machine in order to test instructions.
* **Nice to have**: Familiarity with our test runner, in order to run our tests and update the documentation for doing so

**Volunteers**

_Community members are encouraged to sign up to help with specific tasks, for example:_

* [@zoras](https://github.com/zoras), can help onboarding technical writers to our discussion groups
* [@ioquatix](https://github.com/ioquatix), can help with answering questions about our tests
* [@hsbt](https://github.com/hsbt), happy to review docs pull requests
* [@ioquatix](https://github.com/ioquatix), can walk through current contribution process with technical writer

**Contact info**

Technical writers interested in working on this project should contact [@ioquatix](https://github.com/ioquatix). Please include links to your technical writing work or portfolio/résumé/CV.


***

[For contributors] Propose Your Own?
If nothing on this list interests you, you can always propose your own. Ask a person who is a candidate of the mentor and send an email to Saroj [saroj@zoras.me](mailto:saroj@zoras.me) about the project plan and mentor's recommendation. Interested technical writers can post their details [here as well](https://github.com/google/season-of-docs/blob/main/2023-participants/interested-technical-writers.md)

[For mentor candidates] Propose your project?
Please ask Saroj [saroj@zoras.me](mailto:saroj@zoras.me) about it and add your project in this project. Any Ruby-related projects (interpreter, eco-system, documentation, ...) are welcome.