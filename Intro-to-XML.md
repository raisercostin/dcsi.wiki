# Concepts
- Element - tags `<body>` `<invoice>`
- Attribute: `<... "attribute1"="value1" ...>`
- Entity: `&amp;` `&lt;` `&gt;`
- Namespaces - https://www.ibm.com/developerworks/library/x-namcar/index.html

# XML bindings

## Java
 
- SAX - (push sax) Stateless event driven
- Pull SAX - StAX (JSR-173 in JCP public review): Streaming API for XML
- [XML Pull parsing](#)
- DOM (language neutral) - Memory intensive parse tree
- [XOM](#), JDOM, DOM4J - DOM-like APIs for Java
- JAXB , Castor, [XMLBeans](#) - XML  to Java objects binding document  object  and schema  class
- [digester](#) - rule-based XML processing
- [Jelly](#), [ant](#) - Executable XML
- [RelaxNGCC](#) - syntax-directed approach
 
### JAXB - Object to Xml mapping in java

![architecture](https://2.bp.blogspot.com/-17W3VmY2fq4/WOy8u3xkomI/AAAAAAAAIT4/C33NJXX-WqAqDBGbdEZlnBSHme402vy4gCLcB/s1600/XMLAdapter%2BJAXB%2BExample.jpg)
![tools](https://www.ibm.com/support/knowledgecenter/en/SSEQTP_8.5.5/com.ibm.websphere.base.doc/ae/images/JAXB_architecture.gif)

- https://howtodoinjava.com/jaxb/jaxb-exmaple-marshalling-and-unmarshalling-list-or-set-of-objects/

### XSD & XML Tools

- http://xsd2xml.com/
- XML Schema (XSD) validation - http://www.utilities-online.info/xsdvalidation/#.WrOnmqhuaCo

#### Resources
- see jaxb architecture - https://www.google.ro/search?q=jaxb&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjz3MHTns3ZAhUB16QKHR7JB_0Q_AUICigB&biw=1920&bih=1069#imgrc=Mtse0ufF3KQWaM:
