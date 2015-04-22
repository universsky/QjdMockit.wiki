Welcome to the QjdMockit wiki!


Project Description
This project is based on http://www.telerik.com/fiddler/fiddlercore. You can use our Mock Server to mock HTTP response. This tool is mainly designed for test engineers. The goal is to make it easy to use for even junior test engineers to test their client apps. 

Supported OS
Windows 7 and above
.Net Framework 4.0 required

Why not Fiddler's AutoResponder?
Fiddler's AutoResponder is a little difficult for test engineers to use.
Fiddler's AutoResponder is UI driven. Mock Server is file driven, which gives you more extensibility.
Fiddler's AutoResponder cannot be used to mock response if the request is encrypted and you want to tamper only if the request body contains certain string. It doesn't work either if the response need to be encrypted but you expect to set a plain text response. But the Mock Server can.
This mock server is open source so that you can add additional functions to support your test team.
Other enhancements are provided in Mock Server, such as support for HTTP header/body split in Rule, comment in Rule etc.

Hello World
Add this in Rules.txt (note it's tab instead of white space between url and file name)
[startwith]http://www.jd.com 1.txt
Add a 1.txt file under the Response folder with below content:
HTTP/1.1 200 OK
Content-Length: 15445
Content-Type: text/html; charset=utf-8
Vary: Accept-Encoding
Server: BWS/1.1 Microsoft-HTTPAPI/2.0
Date: Tue, 10 Jun 2014 08:15:53 GMT

hello world!
Launch MockServer.exe
Access http://www.jd.com in browser
You'll see the tampered response


FAQ
Q:If I set tampered response with Chinese characters, the response messed up. What's wrong?
A: Please make sure your response file is encoded in UTF-8, which is the encoding that the Mock Server uses to decode the file bytes.

Q: It doesn't work if Fiddler is started!
A: Please refer to https://mockserver.codeplex.com/documentation#_Toc410288993

Q: This tool is cool but in our case we need blablabla..
A: You can leave your comments in DISCUSSIONS. We will review them and implement good suggestions in next release. 



Mock Server

V 1.2.1 by Allen Chen

INDEX

Mock Server. 

Functionality. 

CONDITION.. 

Usage. 

Set Main Rule. 

Set response file. 

Rule file and response file modification. 

HTTPS support 

Limitation. 

Work with Fiddler. 

Mock for unexist domain. 

Functionality

Define a rule that tells mock server which kind of http request should be mocked. The mock server will return predefined HTTP response for it. HTTPS supported.

Theory

CONDITION

Local 9999 port is not occupied by other programs.

Win 7+

Usage

Set Main Rule

You can find Rules.txt under the root directory of the program and set rules in it. The main rule file defines which request should be mocked and which response should be returned for it.

Priority

Mock Server checks rules from the top down, when it sees current request matches a rule, it will return the response.

Grammar

Exact Match

Sample(Note it’s tab instead of white spaces between url and file path) :

https://www.jd.com/hello?a=2 2.txt

For the request whose url is https://www.jd.com/hello?a=2 it will return the content defined in the 2.txt file under the Response folder.

Match Start

Sample(Note it’s tab instead of white spaces between url and file path) :

[startwith]https://www.jd.com/hello 2.txt

Any request that starts with https://www.jd.com/hello will return the content defined in the 2.txt file under the Response folder.

Match Contains

Sample(Note it’s tab instead of white spaces between url and file path) :

 [contains] hello                 2.txt

Any request whose url contains hello will return the content defined in the 2.txt file under the Response folder. When you use match contains, please put it down if possible, in case the mock server mocks response of other request unexpectedly due to priority.

Append Body Contains

Sample(Note it’s tab instead of white spaces between url and file path) :

 [startwith]http://www.thisisfakedomain123.com[contains]<funcId>10003       2.txt

Any request whose url starts withhttp://www.thisisfakedomain123.com and body contains <funcId>10003 will return the content defined in the 2.txt file under the Response folder.

Two File Mapping

Sample(Note it’s tab instead of white spaces between url and file path) :

https://www.jd.com/hello          h.txt,b.txt

For the request whose url is https://www.jd.com/hello the response will be:

HTTP header：content defined in the h.txt under the Response folder

HTTP Body: content defined in the b.txt under the Response folder

Verb Filter

Sample(Note it’s tab instead of white spaces between url and file path) :

http://www.baidu.com/    1.txt GET  

For the request whose url is http://www.baidu.com/ and the request VERB is GET, return content defined in the 1.txt under the Response folder

Simulate Network Delay

Sample(Note it’s tab instead of white spaces between url and file path) :

http://www.baidu.com/    1.txt +20s

http://www.baidu.com/    +20s

http://www.baidu.com/    +200ms

You can append network delay at the end of a single rule. Support second and millisecond.

Enable Request/Response Converter

This function is used for cases that the request/response is handled in a special way in your system. A  typical case is, the request and response is encrypted, but you expect to set rule for this request and want to make sure only if the request body contains some text, the response is tampered. Besides, you want to set the tampered response in plain text. In such cases, you can use this function.

To use this function, in Mock Server’s App.Config set this to true:

 <add key="EnableConvertService" value="true"/>

To set converter in rule, add [convert] at the end of a single rule (but before the network delay part if there is) . Sample:

[startwith]http://www.thisisfakedomain123.com[contains]<funcId>10003         s.txt  [convert]

This rule means, for any request whose url starts with http://www.thisisfakedomain123.com, the mock server will call request converter first to convert original request body, then checks whether the converted body string contains <funcId>10003, if it does, the mock server will get the content defined in s.txt first and call response converter to get the converted response and return the converted response.

To use this function, you also need a RESTful Service and start that service when the mock is in use

Specification of the request converter：

In Mock Server’s App.Config you can set the interface url of your request convert service. Sample:

<add key="ConvertReqServiceUrl" value="http://localhost:18989/ConvertSvc/ConvertReq"/>

The request converter should accept POST request, convert the posted body and return the converted string.

Specification of the response converter：

In Mock Server’s App.Config you can set the interface url of your response convert service. Sample:

<add key="ConvertRespServiceUrl" value="http://localhost:18989/ConvertSvc/ConvertRespEncrypt"/>

The response converter should accept POST request, convert the posted body and return the converted string.

Comment

Sample(Note it’s tab instead of white spaces between url and file path) :

#http://www.baidu.com/  1.txt

‘#’ can be used for comment if you put it at the beginning of a single rule. You can also add comments in this way

Set response file

All response files need to be put under the response folder

Single File

In Single file mapping mode, a single file need to contain both http header and body. The format is the raw data of HTTP. A simple way to get that is to use fiddler to check the raw data of http response. Sample：

HTTP/1.1 200 OK

Cache-Control: private

Content-Length: 15445

Content-Type: text/html; charset=utf-8

Expires: Tue, 10 Jun 2014 08:16:09 GMT

Vary: Accept-Encoding

Server: BWS/1.1 Microsoft-HTTPAPI/2.0

Cxy_all: baidu+e4a53df3a58897c61662f2b11a4aad45

BDPAGETYPE: 1

BDQID: 0xfa17b2da00011799

BDUSERID: 0

X-Powered-By: HPHP

Date: Tue, 10 Jun 2014 08:15:53 GMT

 

haha

The first row mainly contains http response code. A break line breaks the http header and body.

Two Files

Like single file mode. The difference is the header and body are stored in separate files. This mode is more suitable for image response mock.

Rule file and response file modification

Rule file：

Modification in rule.txt will take effect immediately after saving file.

Response files

Modification in response files will take effect immediately after saving file.

HTTPS support

Refer to Fiddler’s HTTPS documentation if you cannot get it work.

Limitation

Content-Length header and the HTTP code description cannot be tampered at this moment.

Work with Fiddler

When you need to use Fiddler to see the tampered response, please follow below steps:

       Start Mock Server
       Start Fiddler。Make sure the Fiddler option’s Connections->Act as system proxy on startup is unchecked.
       Make sure your app uses Fiddler as the HTTP proxy
       Make sure the Fiddler option’s Gateway->Manual Proxy Configuration is set to：http://localhost:9999。9999 is the default port of the Mock Server。
Mock for unexist domain

Mock Server will start a HTTP server on port 80. You can change local hosts file to map 127.0.0.1 for unexist domain


