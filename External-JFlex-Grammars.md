Below is a list of known JFlex scanner specifications that are not included in JFlex's source tree. 

## Featured projects

### Apache Lucene

A high-performance, full-featured text search engine.
http://lucene.apache.org/

  * [StandardTokenizerImpl.jflex](https://git-wip-us.apache.org/repos/asf?p=lucene-solr.git;a=blob;f=lucene/core/src/java/org/apache/lucene/analysis/standard/StandardTokenizerImpl.jflex) implements Word Break rules from the Unicode Text Segmentation algorithm, as specified in [Unicode Standard Annex #29](http://unicode.org/reports/tr29/)
  * [UAX29URLEmailTokenizerImpl.jflex](https://git-wip-us.apache.org/repos/asf?p=lucene-solr.git;a=blob;f=lucene/analysis/common/src/java/org/apache/lucene/analysis/standard/UAX29URLEmailTokenizerImpl.jflex) implements Word Break rules from the Unicode Text Segmentation algorithm, as specified in [Unicode Standard Annex #29](http://unicode.org/reports/tr29/) as well as URL and e-mail addresses
  * [ClassicTokenizerImpl.jflex](https://git-wip-us.apache.org/repos/asf?p=lucene-solr.git;a=blob;f=lucene/analysis/common/src/java/org/apache/lucene/analysis/standard/ClassicTokenizerImpl.jflex) implements the classic lucene StandardTokenizer up until v3.0 
  * [HTMLStripCharFilter.jflex](https://git-wip-us.apache.org/repos/asf?p=lucene-solr.git;a=blob;f=lucene/analysis/common/src/java/org/apache/lucene/analysis/charfilter/HTMLStripCharFilter.jflex) a CharFilter that wraps another Reader and attempts to strip out HTML constructs.

### idea-jflex

An IntelliJ plugin for Flex files.
[jflex-de/idea-jflex](https://github.com/jflex-de/idea-jflex/)

  * [JFlex.flex](https://github.com/jflex-de/idea-jflex/blob/master/src/main/java/org/intellij/lang/jflex/lexer/JFlex.flex) The lexer for `.flex` files themselves.

### JetBrains IntelliJ IDEA Community Edition

The Java IDE by JetBrains.
https://www.jetbrains.com/idea/

**N.B.** IntelliJ uses a forked version of JFlex. See [issue #199](https://github.com/jflex-de/jflex/issues/199) for details.

  * [gdoc.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/plugins/groovy/groovy-psi/src/org/jetbrains/plugins/groovy/lang/groovydoc/lexer/gdoc.flex) for groovy doc
  * [groovy.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/plugins/groovy/groovy-psi/src/org/jetbrains/plugins/groovy/lang/lexer/groovy.flex) for groovy
  * [Properties.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/plugins/properties/src/com/intellij/lang/properties/parsing/Properties.flex) for properties files
  * [JqlLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/plugins/tasks/tasks-core/jira/src/com/intellij/tasks/jira/jql/JqlLexer.flex) for JIRA jql
  * [xpath-lexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/plugins/xpath/xpath-lang/src/org/intellij/lang/xpath/xpath-lexer.flex) for XPath
  * [FileTemplateTextLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/platform/lang-impl/src/com/intellij/ide/fileTemplates/impl/FileTemplateTextLexer.flex)
  * [rest.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/python/rest/src/com/jetbrains/rest/lexer/rest.flex)
  * [cfg.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/python/src/com/jetbrains/python/buildout/config/lexer/buildout.cfg.flex) for config files
  * [Python.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/python/python-psi-impl/src/com/jetbrains/python/lexer/Python.flex)for Python
  * [PyType.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/python/src/com/jetbrains/python/psi/types/PyType.flex)
  * [regexp-lexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/RegExpSupport/src/org/intellij/lang/regexp/regexp-lexer.flex) for regular expressions

  * [_SPILexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/java/java-impl/src/com/intellij/spi/parsing/_SPILexer.flex)
  * [_JavaDocLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/java/java-psi-impl/src/com/intellij/lang/java/lexer/_JavaDocLexer.flex)
  * [_JavaLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/java/java-psi-impl/src/com/intellij/lang/java/lexer/_JavaLexer.flex)
  * [TemplateTextLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/platform/lang-impl/src/com/intellij/codeInsight/template/impl/TemplateTextLexer.flex)
  * [_MacroLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/platform/lang-impl/src/com/intellij/codeInsight/template/impl/_MacroLexer.flex)
  * [_ScopesLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/platform/lang-impl/src/com/intellij/psi/search/scope/packageSet/lexer/_ScopesLexer.flex)
  * [_DtdLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/xml/xml-psi-impl/src/com/intellij/lexer/_DtdLexer.flex)
  * [_HtmlLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/xml/xml-psi-impl/src/com/intellij/lexer/_HtmlLexer.flex)
  * [_XmlLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/xml/xml-psi-impl/src/com/intellij/lexer/_XmlLexer.flex)

### jSyntaxPane

Text highlighting for many programming languages. [nordfalk/jsyntaxpane](https://github.com/nordfalk/jsyntaxpane)

  * [bash.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/bash.flex) Bash
  * [c.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/c.flex) C
  * [clojure.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/clojure.flex) Clojure
  * [cpp.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/cpp.flex) C++
  * [dosbatch.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/dosbatch.flex) DOS Batch
  * [groovy.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/groovy.flex) Groovy
  * [java.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/java.flex) Java
  * [javascript.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/javascript.flex) JavaScript
  * [jflex.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/jflex.flex) JFlex
  * [lua.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/lua.flex) Lua
  * [properties.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/properties.flex) Properties
  * [python.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/python.flex) Python
  * [ruby.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/ruby.flex) Ruby
  * [scala.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/scala.flex) Scala
  * [sql.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/sql.flex) SQL
  * [tal.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/tal.flex) tal
  * [xhtml.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/xhtml.flex) XHTML
  * [xml.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/xml.flex) XML
  * [xpath.flex](https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers/xpath.flex) XPath

### JSON

  * json-simple parser [fangyidong/json-simple](https://github.com/fangyidong/json-simple)
   [json.lex](https://github.com/fangyidong/json-simple/blob/master/doc/json.lex) A lexer definition for JavaScript Json format.
  * [ovidiu-munteanu/JSON-Parser](https://github.com/ovidiu-munteanu/JSON-Parser/blob/master/jflex/Scanner.jflex) A well docuemnted lexer specification
  * [kimeshan/json-parer](https://github.com/kimeshan/json-parser): [Scanner.flex](https://github.com/kimeshan/json-parser/blob/master/jflex/Scanner.jflex)

### minimal java

Compiles Java to bytecode.

[adamgemmell/minimaljava](https://github.com/adamgemmell/minimaljava)

### Standford NLP (https://stanfordnlp.github.io/CoreNLP/)

  * [negrapenn.flex](https://github.com/stanfordnlp/CoreNLP/blob/master/src/edu/stanford/nlp/trees/international/negra/negrapenn.flex)  A lexer for the Penn Treebank-style context-free version of the [NEGRA corpus](http://www.coli.uni-saarland.de/projects/sfb378/negra-corpus/negra-corpus.html).
  * [WhitespaceLexer.flex](https://github.com/stanfordnlp/CoreNLP/blob/master/src/edu/stanford/nlp/process/WhitespaceLexer.flex) A very simple white-space lexer.

### Weka (http://www.cs.waikato.ac.nz/ml/weka/)

  * [json](https://svn.cms.waikato.ac.nz/svn/weka/trunk/weka/src/main/java/weka/core/json/Scanner.jflex)

## Other implementations


### Arboreal XML browser (http://archimedes.fas.harvard.edu/arboreal/)

  * Several JFlex scanner specifications (*.lex files) are included in the source code tar.gz, in the root of the tree. 


### Blendify

Uses a custom grammar to describe tests.

[Cris21395/Blendify](https://github.com/Cris21395/Blendify/blob/master/src/jflex_cup/lexer.lex)

### cminor

A compiler for "C minor" (a reduced version of the C programming language) that produces AT&T assembly.
[bdusell/cmior](https://github.com/bdusell/cminor)

### djinni
  * [YamlLexer.flex](https://cs.corp.google.com/piper///depot/google3/third_party/djinni/intellij-plugin/src/com/dropbox/djinni/ideaplugin/YamlLexer.flex). A lexer definition for yml files.


### J-ISIS (https://github.com/J-ISIS)

  * [SchScanner.flex](https://github.com/J-ISIS/jisis/blob/master/Search%20Engine/src/org/unesco/jisis/core/searchengine/SchScanner.flex)

### JAMWiki (http://jamwiki.org)

Look for *.jflex files: 

  * https://sourceforge.net/p/jamwiki/svn/HEAD/tree/wiki/trunk/jamwiki-core/src/main/jflex/

### OstermillerUtil Java Utilities (http://ostermiller.org/utils/)

  * UberProperties lexer: [PropertiesLexer.lex](http://ostermiller.org/utils/PropertiesLexer.lex.html) 

### OpenGrok (http://opengrok.github.io/OpenGrok/)

  * [All .lex or .lexh files in project](https://github.com/oracle/OpenGrok/search?utf8=✓&q=extension%3Alex+extension%3Alexh&type=Code)

Alternatively look in each (sub)directory for *.lex files:
 
  * https://github.com/oracle/opengrok/tree/master/opengrok-indexer/src/main/resources/analysis/
  * https://github.com/oracle/opengrok/tree/master/opengrok-indexer/src/main/resources/search/context/ 

### RSyntaxTextArea (http://fifesoft.com/rsyntaxtextarea/)

Look for `*.flex` files: 

  * https://github.com/bobbylight/RSyntaxTextArea/tree/master/RSyntaxTextArea/src/main/java/org/fife/ui/rsyntaxtextarea/modes

### Schedulix (https://github.com/schedulix/schedulix)

  * [CmdLineScanner.jlex](https://github.com/schedulix/schedulix/blob/master/src/server/parser/cmdline/CmdLineScanner.jlex)
  * [Scanner.jlex](https://github.com/schedulix/schedulix/blob/master/src/server/parser/Scanner.jlex)
  * [ExprScanner.jlex](https://github.com/schedulix/schedulix/blob/master/src/server/parser/triggerexpr/ExprScanner.jlex)
  * [MiniScanner.jlex](https://github.com/schedulix/schedulix/blob/master/src/shell/MiniScanner.jlex)
  * [MiniParse.jlex](https://github.com/schedulix/schedulix/blob/master/src/tools/MiniParse.jlex)
  * [Scanner.jlex](https://github.com/schedulix/schedulix/blob/master/src/tools/Scanner.jlex)



## Articles and examples

### Github sample: calculator

[PW486/calculator-compiler](https://github.com/PW486/calculator-compiler)


### Course: opencourses "Formal Languages Compilers" (2016)

  * [Course material](http://staff.polito.it/silvano.rivoira/FormalLanguagesCompilers/materials.htm) by Silvano Rivoira
  * [opencourses/formal_languages_and_compilers](https://github.com/opencourses/formal_languages_and_compilers)

### Course: Format Language and compilers

[eux90/FLC](https://github.com/eux90/FLC) Solution of exams

### Github sample: Chronicles (2016)

Learn how to create a new programming language and write your own compiler.

[hexpheus/Chronicle](https://github.com/hexpheus/Chronicle)


### Article: "Handling Uncommon File Formats - Introducing Lexers" (2008)

in [Java ranch](http://www.javaranch.com/journal/2008/04/Journal200804.jsp#a4).
See .zip file from link "in this file"

### Article: "Converting MIF to XML - Java Version" (2007)

[Article](http://qnot.org/2007/02/01/converting-mif-to-xml---java-version/)
