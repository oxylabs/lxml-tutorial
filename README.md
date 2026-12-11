# lxml Tutorial: XML Processing and Web Scraping With lxml

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=lxml&color=brightgreen" />](https://github.com/topics/lxml) [<img src="https://img.shields.io/static/v1?label=&message=Web%20Scraping&color=important" />](https://github.com/topics/web-scraping)

- [What is lxml?](#what-is-lxml)
- [Installation](#installation)
- [Creating a simple XML document](#creating-a-simple-xml-document)
- [The Element class](#the-element-class)
- [The SubElement class](#the-subelement-class)
- [Setting text and attributes](#setting-text-and-attributes)
- [Parse an XML file using LXML in Python](#parse-an-xml-file-using-lxml-in-python)
- [Finding elements in XML](#finding-elements-in-xml)
- [Handling HTML with lxml.html](#handling-html-with-lxmlhtml)
- [lxml web scraping tutorial](#lxml-web-scraping-tutorial)
- [Conclusion](#conclusion)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

In this lxml Python tutorial, we will explore the lxml library. We will go through the basics of creating XML documents and then jump on processing XML and HTML documents. Finally, we will put together all the pieces and see how to extract data using lxml. 

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/lxml-tutorial?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&groupid=877).

## What is lxml?

[lxml](https://lxml.de/) is a Python library for processing XML and HTML. It binds the C
libraries `libxml2` and `libxslt`, which is why it is markedly faster than Python's own parsers,
and it supports full XPath 1.0 and XSLT — neither of which Beautiful Soup offers natively.

Two modules do most of the work. `lxml.etree` handles well-formed XML, with an API close to the
standard library's `ElementTree`. `lxml.html` is the forgiving parser for real web pages, which
are rarely valid XML. This tutorial covers building documents, parsing them, querying with
XPath, and then applying all of it to a live page.

## Installation

The best way to download and install the lxml library is to use the pip package manager. This works on Windows, Mac, and Linux:

```shell
pip3 install lxml
```

## Creating a simple XML document

A very simple XML document would look like this:

```xml
<root>
    <branch>
        <branch_one>
        </branch_one>
        <branch_one>
        </branch_one >
    </branch>
</root>
```

## The Element class

To create an XML document using python lxml, the first step is to import the `etree` module of lxml:

```python
>>> from lxml import etree
```

In this example, we will create an HTML, which is XML compliant. It means that the root element will have its name as html:

```python
>>> root = etree.Element("html")
```

Similarly, every html will have a head and a body:

```python
>>> head = etree.Element("head")
>>> body = etree.Element("body")
```

To create parent-child relationships, we can simply use the append() method.

```python
>>> root.append(head)
>>> root.append(body)
```

This document can be serialized and printed to the terminal with the help of `tostring()` function:

```python
>>> print(etree.tostring(root, pretty_print=True).decode())
```

## The SubElement class

Creating an `Element` object and calling the `append()` function can make the code messy and unreadable. The easiest way is to use the `SubElement` type:

```python
body = etree.Element("body")
root.append(body)

# is same as 

body = etree.SubElement(root,"body")
```

## Setting text and attributes

Here are the examples:

```python
para = etree.SubElement(body, "p")
para.text="Hello World!"
```

Similarly, attributes can be set using key-value convention:

```python
para.set("style", "font-size:20pt")
```

One thing to note here is that the attribute can be passed in the constructor of SubElement:

```python
para = etree.SubElement(body, "p", style="font-size:20pt", id="firstPara")
para.text = "Hello World!"
```

Here is the complete code:

```python
from lxml import etree
 
root = etree.Element("html")
head = etree.SubElement(root, "head")
title = etree.SubElement(head, "title")
title.text = "This is Page Title"
body = etree.SubElement(root, "body")
heading = etree.SubElement(body, "h1", style="font-size:20pt", id="head")
heading.text = "Hello World!"
para = etree.SubElement(body, "p",  id="firstPara")
para.text = "This HTML is XML Compliant!"
para = etree.SubElement(body, "p",  id="secondPara")
para.text = "This is the second paragraph."
 
etree.dump(root)  # prints everything to console. Use for debug only
```

Add the following lines at the bottom of the snippet and run it again:

```python
with open(‘input.html’, ‘wb’) as f:
    f.write(etree.tostring(root, pretty_print=True)
```

## Parse an XML file using LXML in Python

Save the following snippet as input.html.

```html
<html>
  <head>
    <title>This is Page Title</title>
  </head>
  <body>
    <h1 style="font-size:20pt" id="head">Hello World!</h1>
    <p id="firstPara">This HTML is XML Compliant!</p>
    <p id="secondPara">This is the second paragraph.</p>
  </body>
</html>
```

To get the root element, simply call the `getroot()` method.

```python
from lxml import etree
 
tree = etree.parse('input.html')
elem = tree.getroot()
etree.dump(elem) #prints file contents to console
```

The lxml.etree module exposes another method that can be used to parse contents from a valid xml string — `fromstring()`

```python
xml = '<html><body>Hello</body></html>'
root = etree.fromstring(xml)
etree.dump(root)
```

If you want to dig deeper into parsing, we have already written a tutorial on [BeautifulSoup](https://oxylabs.io/blog/beautiful-soup-parsing-tutorial?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&groupid=877), a Python package used for parsing HTML and XML documents. 

## Finding elements in XML

Broadly, there are two ways of finding elements using the Python lxml library. The first is by using the Python lxml querying languages: XPath and ElementPath.

```python
tree = etree.parse('input.html')
elem = tree.getroot()
para = elem.find('body/p')
etree.dump(para)
 
# Output 
# <p id="firstPara">This HTML is XML Compliant!</p>
```

Similarly, `findall()` will return a list of all the elements matching the selector.

```python
elem = tree.getroot()
para = elem.findall('body/p')
for e in para:
    etree.dump(e)
 
# Outputs
# <p id="firstPara">This HTML is XML Compliant!</p>
# <p id="secondPara">This is the second paragraph.</p>
```

Another way of selecting the elements is by using XPath directly

```python
para = elem.xpath('//p/text()')
for e in para:
    print(e)
 
# Output
# This HTML is XML Compliant!
# This is the second paragraph.
```

## Handling HTML with lxml.html

Here is the code to print all paragraphs from the same HTML file.

```python
from lxml import html
with open('input.html') as f:
    html_string = f.read()
tree = html.fromstring(html_string)
para = tree.xpath('//p/text()')
for e in para:
    print(e)
 
# Output
# This HTML is XML Compliant!
# This is the second paragraph
```

## lxml web scraping tutorial 

Now that we know how to parse and find elements in XML and HTML, the only missing piece is getting the HTML of a web page.

For this, the Requests library is a great choice:

```
pip install requests
```

Once the requests library is installed, HTML of any web page can be retrieved using  `get()` method. Here is an example.

```python
import requests
 
response = requests.get('http://books.toscrape.com/')
print(response.text)
# prints source HTML
```

Here is a quick example that prints a list of countries from Wikipedia:

```python
import requests
from lxml import html
 
response = requests.get('https://en.wikipedia.org/wiki/List_of_countries_by_population_in_2010')
 
tree = html.fromstring(response.text)
countries = tree.xpath('//span[@class="flagicon"]')
for country in countries:
    print(country.xpath('./following-sibling::a/text()')[0])
```

The following modified code prints the country name and image URL of the flag.

```python
for country in countries:
    flag = country.xpath('./img/@src')[0]
    country = country.xpath('./following-sibling::a/text()')[0]
    print(country, flag)
```

## Conclusion

If you wish to find out more about XML Processing and Web Scraping With lxml, see our [blog post](https://oxylabs.io/blog/lxml-tutorial?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Building XML | Documents assembled from `Element` and `SubElement` rather than string concatenation |
| Text and attributes | Setting and reading node text and attributes on a built tree |
| Parsing files | An XML file read from disk into a tree you can query |
| Finding nodes | `find`, `findall` and XPath over a parsed document |
| HTML handling | `lxml.html` for real-world markup that is not well-formed XML |
| Web scraping | A live page parsed and reduced to the fields you want, end to end |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### lxml or Beautiful Soup?

lxml is faster and gives you XPath; Beautiful Soup has a gentler API and can use lxml underneath as its parser. For large documents or complex queries, lxml directly. For quick extraction, either. See the [Beautiful Soup tutorial](https://github.com/oxylabs/web-scraping-data-parsing-beautiful-soup).

### When do I use `lxml.html` instead of `lxml.etree`?

Whenever the input is a web page. `etree` expects well-formed XML and raises on the unclosed tags that ordinary HTML is full of; `lxml.html` recovers from them the way a browser does.

### Why does my XPath return an empty list?

Usually a namespace or a leading-slash problem. `//tag` searches the whole document, `./tag` only direct children of the current node. For namespaced XML, pass a `namespaces` dict to `xpath()`.

### Can lxml fetch pages as well as parse them?

`lxml.html.parse` accepts a URL, but it has no proxy, retry or rendering support. Fetch with `requests` or [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&groupid=877) and hand the result to lxml.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&groupid=877) — managed fetching and rendering, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&groupid=877)
- [lxml tutorial](https://oxylabs.io/blog/lxml-tutorial?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&groupid=877) — the full write-up of this tutorial
- [Beautiful Soup parsing tutorial](https://github.com/oxylabs/beautiful-soup-parsing-tutorial)
- [How to parse XML in Python](https://github.com/oxylabs/how-to-parse-xml-in-python)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=lxml-tutorial&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
