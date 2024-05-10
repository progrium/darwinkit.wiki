<head>
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
</head>
<body>
Before commit 6a98f82 method parameters that used a pointer to a
pointer type did not work. After this commit support for using
pointer to pointer types can work. There is still one issue. All the
methods in all the classes were generated using the old code. So a
lot of methods like those that returned an NSError thru an argument
do not work.<br>
<br>
<u>What commit 6a98f82 does</u><br>
When generating Go wrapper code if a method's parameter is a pointer
to pointer type (e.g. error:(NSError * _Nullable *)error) the
parameter's type is set to unsafe.Pointer. Code that would use this
parameter would declare a variable (e.g. var myError
foundation.Error) and then pass the variable to the method by
wrapping it in an unsafe.Pointer call (e.g
unsafe.Pointer(&amp;myError)). <br>
<br>
<b>Function signature examples</b><br>
<u>Function signature generated before commit 6a98f82:</u><br>
func NewXMLDocumentWithXMLStringOptionsError(string_ string, mask
XMLNodeOptions, error IError) XMLDocument<br>
<br>
<u>Function signature generated after commit 6a98f82:</u><br>
func NewXMLDocumentWithXMLStringOptionsError(string_ string, mask
XMLNodeOptions, error unsafe.Pointer) XMLDocument<br>
<br>
<u>Original Objective-C function signature:</u><br>
- (instancetype)initWithXMLString:(NSString *)string <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
options:(NSXMLNodeOptions)mask <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
error:(NSError * _Nullable *)error;<br>
<br>
<u>Example error message when trying to compile a program using an outdated
function signature:</u><br>
./xmltest.go:34:63: cannot use unsafe.Pointer(&amp;myError) (value
of type unsafe.Pointer) as foundation.IError value in argument to
f.NewXMLDocumentWithXMLStringOptionsError: unsafe.Pointer does not
implement foundation.IError (missing method Autorelease)<br>
<br>
<br>
These steps will help fix the problem. It assumes you are using a
git repo and it is at commit 6a98f82 or newer. If you are not then
simply download the most recent version of MacDriver or run 'git
pull'. Then follow these directions:<br>
<br>
<ol>
<li>cd to your MacDriver folder.</li>
<li>Run this command: make generate/symbols.zip</li>
<li>Run this command: go generate ./macos/&lt;framework name&gt;</li>
</ol>
<br>
&lt;framework name&gt; can be any folder name in the macos folder.<br>
Example: go generate ./macos/foundation<br>
&nbsp;<br>
Now you should be able to use all methods in the framework that use
a pointer to pointer type.<br>
<br>
If everything is working this test program should pass both tests.<br>
<u><br>
How to run this program</u><br>
<ol>
<li>Save this program to a file called xmltest.go.</li>
<li>In the same folder as this file run: go mod init program</li>
<li>Open the go.mod file and add these lines at the end of the
file: <br>
require github.com/progrium/macdriver v0.5.0&nbsp;  <br>
replace github.com/progrium/macdriver =&gt; &lt;path to your
macdriver folder&gt;&nbsp; </li>
<li>To run this program use: go run main.go</li>
</ol>
<br>
// Description: test generating a NSError using the XMLDocument
class<br>
<br>
package main<br>
<br>
import "fmt"<br>
import f "github.com/progrium/macdriver/macos/foundation"<br>
import "unsafe"<br>
<br>
<br>
func main() {<br>
&nbsp;&nbsp; &nbsp;testWithProblem()<br>
&nbsp;&nbsp; &nbsp;testWithoutProblem()<br>
}<br>
<br>
// Use a bad string to try to make a XML document. It should fail to
create one.<br>
func testWithProblem() {<br>
&nbsp;&nbsp; &nbsp;inputStr := "BUG&lt;root&gt;&lt;element&gt;Some
text&lt;/element&gt;&lt;/root&gt;"<br>
&nbsp;&nbsp; &nbsp;options := f.XMLNodePreserveWhitespace<br>
&nbsp;&nbsp; &nbsp;var myError f.Error<br>
&nbsp;&nbsp;
&nbsp;f.NewXMLDocumentWithXMLStringOptionsError(inputStr, options,
unsafe.Pointer(&amp;myError))<br>
&nbsp;&nbsp; &nbsp;if myError.IsNil() == false {<br>
&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;fmt.Println("Testing with
problem string...pass")<br>
&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;//fmt.Printf("Error code: %d\t
domain:%s\t&nbsp; userInfo:%s\n", myError.Code, myError.Domain,
myError.UserInfo)<br>
&nbsp;&nbsp; &nbsp;} else {<br>
&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;fmt.Println("Testing with
problem string...fail")<br>
&nbsp;&nbsp; &nbsp;}<br>
}<br>
<br>
// Use a good string to try to make a XML document. It should
succeed<br>
func testWithoutProblem() {<br>
&nbsp;&nbsp; &nbsp;inputStr := "&lt;root&gt;&lt;element&gt;Some
text&lt;/element&gt;&lt;/root&gt;"<br>
&nbsp;&nbsp; &nbsp;options := f.XMLNodePreserveWhitespace<br>
&nbsp;&nbsp; &nbsp;var myError f.Error<br>
&nbsp;&nbsp;
&nbsp;f.NewXMLDocumentWithXMLStringOptionsError(inputStr, options,
unsafe.Pointer(&amp;myError))<br>
&nbsp;&nbsp; &nbsp;if myError.IsNil() == true {<br>
&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;fmt.Println("Testing with good
string...pass")<br>
&nbsp;&nbsp; &nbsp;} else {<br>
&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;fmt.Println("Testing with good
string...fail")<br>
&nbsp;&nbsp; &nbsp;}<br>
}
