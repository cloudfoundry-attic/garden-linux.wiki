To get decent support for Go in IntelliJ IDEA:

1. [Download](https://www.jetbrains.com/idea/download/) IntelliJ IDEA 14.1 or later.
1. Start IntelliJ.
1. Install the latest alpha of the [IntelliJ Go Plugin](https://github.com/go-lang-plugin-org/go-lang-idea-plugin) and follow the instructions there to add the alpha repository to IntelliJ and install version 0.9.300 or later of the plugin.
1. Edit `/Applications/IntelliJ IDEA 14.1 CE.app/Contents/Info.plist` (or equivalent for your version of IntelliJ) and add the following to the VMOptions:<br/>`-Dgo.target.os=linux`<br/>This enables navigation to Linux-specific source code.
1. Edit `Applications/IntelliJ IDEA 14.1 CE.app/Contents/bin/idea.vmoptions` (or equivalent for your version of IntelliJ) and change the maximum heap and permgen sizes as follows: `Xmx=2048m` and `XX:MaxPermSize=768m`.
1. Restart IntelliJ.
1. Set the keymap to "Mac OS X 10.5+" (search for "Keymap" in Preferences).
1. Add an external tool for running ginkgo against the current package:
    1. Under preferences, search for "External Tools".
    1. Add an external tool with name `ginkgo`, uncheck the "Synchronize fileas after execution", specify program `ginkgo`, parameters `watch -race $FileDir$`, and working directory `$FileDir$`.
    1. Click "Ok" and then "Apply".

To run ginkgo when a file is open, click on `Tools->Externals Tools->ginkgo`. This will run ginkgo against the package containing the file and then monitor files in the package being changed and run ginkgo again.

## Favourite Features

* cmd+b: Go to the definition of the identifier under the cursor.
* cmd+7: View the 