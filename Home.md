This library was written for my web-service [http://dungeonmaster.ru](http://dungeonmaster.ru), for it uses old-school forum-style, which requires BBCode.

There are plenty of fish in the sea, like [https://bbcode.codeplex.com](https://bbcode.codeplex.com), but it doesn't provide reverse parsing, which is necessary feature for me.
For the obvious reason that displaying posts (html version) is more often issue than editing it (bb version), it is necessary to keep text in your database in html format. As long as you need to let users update their posts, you need to be able to parse html back to bb.

The project is still in development: for example, i need to make it more safe, for right now it is possible to put html-tags inside the code.

How to use it?

`using BBCodeParser;`

`public class HelloWorld`
`{`
   `public static void Main(params string[] args)`
   `{`
       `var bbParser = new BBParser(new[] {`
                                  `new BBTag("b", "<strong>", "</strong>"),`
                                  `new BBTag("i", "<em>", "</em>"),`
                                  `new BBTag("link", "<a href=\"{url}\">", "</a>", new Dictionary<string, string>{{"url", "href"}}),`
                                  `new BBTag("img", "<img src=\"{url}\">", new Dictionary<string, string>{{"url", "src"}})`

      `var html = bbParser.ParseToHtml("[b]hello, [i]world[/i][/b]"); // <strong>hello, <em>world</em></strong>`
      `var bb = bbParser.ParseToBB(html); // [b]hello, [i]world[/i][/b]`

      `var htmlLink = bbParser.ParseToHtml("[link url=\"http://google.com\"]Google[/link]"); // <a href="http://google.com">Google</a>`
      `var bbLink = bbParser.ParseToBB(htmlLink); // [link url="http://google.com"]Google[/link]`

      `var htmlImage = bbParser.ParseToHtml("[img url=\"myimage.jpg\"]"); // <img src="myimage.jpg">`
      `var bbImage = bbParser.ParseToBB(htmlImage); //[img url="myimage.jpg"]`
   `}`
`}`