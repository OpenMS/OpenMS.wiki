Since macOS 10.15 notarization is required for an app to not be blocked by the Gatekeeper if downloaded from the internet.
Notarization is only possible with a paid (99 Euro per year) Apple Developer Membership.
If it is not notarized, users need to remove the quarantine flag manually on the command-line.

However, even if we would pay the fees again, we need to re-structure our package, since nested Apps in DMGs are not really working well during notarization.
This is what I wrote and received from the Apple Developer Support (1 support request per paid year):

***
## First answer, see the inline question from me:

I’m responding to your question about how to distribute your product, which includes both GUI apps and command-line tools, in the face of macOS’s Gatekeeper checks.  You wrote:

> The executables, however, cannot be clicked and on 10.14 on a colleagues
MBP not even be executed from a Terminal (without allowing Gatekeeper
to run it, for every tool for the first time).

I want to stress that these two cases are very different:

* When you double click a command-line tool in the Finder, the system passes the open event to Terminal.  Terminal then does a Gatekeeper evaluation on the tool, and it’s that evaluation that determines whether it will open a new shell window and run the tool in that.

This process has not changed in recent releases and is kinda bumpy.

* The second case is running a command-line tool from a shell window in Terminal.  Historically Gatekeeper did not get involved here. However, this has changed in macOS 10.15, where Gatekeeper is involved, at least minimally, in all code execution.

Note: For detailed information about recent changes to Gatekeeper, watch WWDC 2019 Session 701 “Advances in macOS Security”, and especially the summary leading up to slide 39.

<https://developer.apple.com/videos/play/wwdc2019/701/>

There are many different ways that you can resolve this issue, but none of them will meet all of your requirements.  The best way forward depends on the relative weight you give to those requirements.  For example:

* Double-clicking command-line tools in the Finder is a relatively unusual practice.  Most folks who care about command-line tools will run them from Terminal.  If you’re prepared to compromise on that requirement, that’ll make this task easier.

* Alternatively, drag installing complex products like yours is also relatively unusual.  If you switched to an installer package, that would make things a lot easier.

* If you can’t compromise on either of the above, you could still meet your requirements, albeit at the cost of significantly restructuring how your product is packaged.  For example, if you embed all of your libraries and command-line tools inside an app bundle and then populate your `bin` directory with symlinks to your command-line tools rather than the tools themselves, you can get a pretty reasonable user experience.

* Another option is to have a GUI app with an Install Command-Line Tools menu command that writes out this directory of symlinks.  A number of popular GUI apps support this model (for example, the text editor I used to write this response, BBEdit, has a `bbedit` command-line tool).

I’m happy to help you implement any one of these approaches, so my advice is that you think about how you /want/ this to work, and then write back and I’ll explain the path forward.

Share and Enjoy

***

## My reply

thank you for your quick reply!

I was already expecting that the two use-cases (clicking on an executable in Finder and running it from the Terminal) would be treated different,
however I wanted to mention the behaviour in case it is helpful. The video was helpful to understand a bit more, thanks.

Indeed we can easily compromise on that part, since we also do not expect users to click the executables.
Actually we were happy with our automated process until we decided to switch our builds to Catalina to start notarising our apps.
It could well be that the clicking of the executables never worked.
For the execution from the Terminal however our goal would be that no popup or user interaction would be needed (except for during installation of the whole software package).
Is that possible?

We can also compromise on the type of packaging, however I am not sure how much work it requires to switch from a DMG to an installer. 
We are using CMake/CPack. I assume the packaging type „productbuild“ is what you are referring to in this setup? We can certainly invest in some developments to this end but
our capacities as an open-source project are a bit limited and the CPack components are (to be honest) currently not well structured.

To sum up, it would be nice if we could get some feedback on how to go forward with a DMG in the short future and if possible at least some hints on how
to structure and correctly sign the components as soon as we switch to an installer.

Best wishes
Julianus

***

## Answer to my reply

You wrote:

> For the execution from the Terminal however our goal would be that no
popup or user interaction would be needed (except for during
installation of the whole software package). Is this possible?

Yes.  I know of two ways that will definitely achieve this goal:

* If you switch to an installer package, Gatekeeper will kick in when the user first opens the package.  If the user approves that and continues the installation, there will be no further Gatekeeper alerts for any of the apps or tools installed by that package.

* If you ship a GUI app with all of your libraries and command-line tools embedded within it, Gatekeeper will require the user to approve the first launch of that app.  After that, there will no further Gatekeeper alerts for the app or any of the tools embedded within the app.

Note: You can make it easier for the user to access the tools embedded within the app by including a directory of symlinks for those tools on your disk image.  Alternatively, you could add a ‘save symlinks’ command to the app that would save this directory in a location of the user’s choosing.

I assume the packaging type `productbuild` is what you are referring
to in this setup?

Yes.  If you’re already building from the command line, building an installer package using `productbuild` should come relatively naturally to you.

While I don’t support the installer, and thus I’m hardly an expert on this topic, my experience is that creating a basic installer package is remarkably simple.  For example, if you have a ‘root’ — a directory that mirrors the on-disk root file system structure — like so:

$ find MyProductRoot
MyProductRoot
MyProductRoot/usr
MyProductRoot/usr/local
MyProductRoot/usr/local/MyProduct
MyProductRoot/usr/local/MyProduct/true

you can build an installer package from it like so:

$ productbuild --sign "Developer ID Installer" --root MyProductRoot MyProduct.pkg

If you have any follow-up questions about the installer, let me know and I’ll pass this incident over to our installer specialist.  And if you have any other questions related to this topic, don’t hesitate to ask me.

Share and Enjoy

***