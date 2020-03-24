# Loading ULTRACODE in your web browser
To load ULTRACODE in a web browser, first go to [https://repl.it/github/henrymartin5/ultracode](https://repl.it/github/henrymartin5/ultracode) and click the "done" button.![](https://ULTRACODE-ide.henrymartin4.repl.co/img1.png)

Next, click the new file button. ![](https://ULTRACODE-ide.henrymartin4.repl.co/img2.png)

Type "main.uc" and press enter.![](https://ULTRACODE-ide.henrymartin4.repl.co/img3.png)

To use ULTRACODE, first, initialize the ULTRACODE module.
```
import uc
IdentityHash = uc.init()
```
Next, add your code. Note that the code here is just an example, as you can use any python feature here. See what you can come up with!
_**QUICK TIP: All ULTRACODE functions must have your identity hash as the last parameter.**_
```
print("Three cheers for ULTRACODE!")
uc.loop(3, "print('Hip! Hip! Hooray!!!')", IdentityHash)
```
And, once you're ready, exit the ULTRACODE script.
```
uc.exit(IdentityHash)
```
Finally, run the script, enter your filename, type 2, press enter, and your program will load. Voila!