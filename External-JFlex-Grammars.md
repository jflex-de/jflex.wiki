Below is a list of known JFlex scanner specifications that are not included in JFlex's source tree. 

## Featured projects

### Apache Lucene (http://lucene.apache.org/core)

A high-performance, full-featured text search engine.

  * [StandardTokenizerImpl.jflex](https://git-wip-us.apache.org/repos/asf?p=lucene-solr.git;a=blob;f=lucene/core/src/java/org/apache/lucene/analysis/standard/StandardTokenizerImpl.jflex)
  * [UAX29URLEmailTokenizerImpl.jflex](https://git-wip-us.apache.org/repos/asf?p=lucene-solr.git;a=blob;f=lucene/analysis/common/src/java/org/apache/lucene/analysis/standard/UAX29URLEmailTokenizerImpl.jflex)
  * [ClassicTokenizerImpl.jflex](https://git-wip-us.apache.org/repos/asf?p=lucene-solr.git;a=blob;f=lucene/analysis/common/src/java/org/apache/lucene/analysis/standard/ClassicTokenizerImpl.jflex)
  * [HTMLStripCharFilter.jflex](https://git-wip-us.apache.org/repos/asf?p=lucene-solr.git;a=blob;f=lucene/analysis/common/src/java/org/apache/lucene/analysis/charfilter/HTMLStripCharFilter.jflex)

### idea-jflex (https://github.com/jflex-de/idea-jflex/)

A IntelliJ plugin for Flex files.

  * [JFlex.flex](https://github.com/jflex-de/idea-jflex/blob/master/src/org/intellij/lang/jflex/lexer/JFlex.flex)


### JetBrains IntelliJ IDEA Community Edition (http://www.jetbrains.org/)

**N.B.** IntelliJ uses a forked version of JFlex. See [issue #199](https://github.com/jflex-de/jflex/issues/199) for details.

  * [_SPILexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/java/java-impl/src/com/intellij/spi/parsing/_SPILexer.flex)
  * [_JavaDocLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/java/java-psi-impl/src/com/intellij/lang/java/lexer/_JavaDocLexer.flex)
  * [_JavaLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/java/java-psi-impl/src/com/intellij/lang/java/lexer/_JavaLexer.flex)
  * [TemplateTextLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/platform/lang-impl/src/com/intellij/codeInsight/template/impl/TemplateTextLexer.flex)
  * [_MacroLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/platform/lang-impl/src/com/intellij/codeInsight/template/impl/_MacroLexer.flex)
  * [FileTemplateTextLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/platform/lang-impl/src/com/intellij/ide/fileTemplates/impl/FileTemplateTextLexer.flex)
  * [_ScopesLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/platform/lang-impl/src/com/intellij/psi/search/scope/packageSet/lexer/_ScopesLexer.flex)
  * [gdoc.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/plugins/groovy/groovy-psi/src/org/jetbrains/plugins/groovy/lang/groovydoc/lexer/gdoc.flex)
  * [groovy.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/plugins/groovy/groovy-psi/src/org/jetbrains/plugins/groovy/lang/lexer/groovy.flex)
  * [Properties.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/plugins/properties/src/com/intellij/lang/properties/parsing/Properties.flex)
  * [JqlLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/plugins/tasks/tasks-core/jira/src/com/intellij/tasks/jira/jql/JqlLexer.flex)
  * [lexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/plugins/xpath/xpath-lang/src/org/intellij/lang/xpath/xpath-lexer.flex)
  * [rest.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/python/rest/src/com/jetbrains/rest/lexer/rest.flex)
  * [cfg.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/python/src/com/jetbrains/python/buildout/config/lexer/buildout.cfg.flex)
  * [Python.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/python/src/com/jetbrains/python/lexer/Python.flex)
  * [PyType.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/python/src/com/jetbrains/python/psi/types/PyType.flex)
  * [lexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/RegExpSupport/src/org/intellij/lang/regexp/regexp-lexer.flex)
  * [_DtdLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/xml/xml-psi-impl/src/com/intellij/lexer/_DtdLexer.flex)
  * [_HtmlLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/xml/xml-psi-impl/src/com/intellij/lexer/_HtmlLexer.flex)
  * [_XmlLexer.flex](https://upsource.jetbrains.com/idea-ce/file/HEAD/xml/xml-psi-impl/src/com/intellij/lexer/_XmlLexer.flex)

### Jsyntaxpane (https://github.com/nordfalk/jsyntaxpane)

Text highlighting for many programming languages.

  * https://github.com/nordfalk/jsyntaxpane/tree/master/jsyntaxpane/src/main/jflex/jsyntaxpane/lexers

### json-simple parser (https://github.com/fangyidong/json-simple)

  * [json.lex](https://github.com/fangyidong/json-simple/blob/master/doc/json.lex) A lexer definition for JavaScript Json format.

### Standford NLP (https://stanfordnlp.github.io/CoreNLP/)

  * [negrapenn.flex](https://github.com/stanfordnlp/CoreNLP/blob/master/src/edu/stanford/nlp/trees/international/negra/negrapenn.flex)  A lexer for the Penn Treebank-style context-free version of the [NEGRA corpus](http://www.coli.uni-saarland.de/projects/sfb378/negra-corpus/negra-corpus.html).
  * [WhitespaceLexer.flex](https://github.com/stanfordnlp/CoreNLP/blob/master/src/edu/stanford/nlp/process/WhitespaceLexer.flex) A very simple white-space lexer.

### Weka (http://www.cs.waikato.ac.nz/ml/weka/)

  * [Scanner.jflex](https://svn.cms.waikato.ac.nz/svn/weka/trunk/weka/src/main/java/weka/core/json/Scanner.jflex)
  * [Scanner.jflex](https://svn.cms.waikato.ac.nz/svn/weka/trunk/weka/src/main/java/weka/core/mathematicalexpression/Scanner.jflex)
  * [Scanner.jflex](https://svn.cms.waikato.ac.nz/svn/weka/trunk/weka/src/main/java/weka/filters/unsupervised/instance/subsetbyexpression/Scanner.jflex)

## Other implementations

### Arboreal XML browser (http://archimedes.fas.harvard.edu/arboreal/)

  * Several JFlex scanner specifications (*.lex files) are included in the source code tar.gz, in the root of the tree. 

### djinni
  * [YamlLexer.flex](https://cs.corp.google.com/piper///depot/google3/third_party/djinni/intellij-plugin/src/com/dropbox/djinni/ideaplugin/YamlLexer.flex). A lexer definition for yml files.


### Schedulix (https://github.com/schedulix/schedulix)

  * [CmdLineScanner.jlex](https://github.com/schedulix/schedulix/blob/master/src/server/parser/cmdline/CmdLineScanner.jlex)
  * [Scanner.jlex](https://github.com/schedulix/schedulix/blob/master/src/server/parser/Scanner.jlex)
  * [ExprScanner.jlex](https://github.com/schedulix/schedulix/blob/master/src/server/parser/triggerexpr/ExprScanner.jlex)
  * [MiniScanner.jlex](https://github.com/schedulix/schedulix/blob/master/src/shell/MiniScanner.jlex)
  * [MiniParse.jlex](https://github.com/schedulix/schedulix/blob/master/src/tools/MiniParse.jlex)
  * [Scanner.jlex](https://github.com/schedulix/schedulix/blob/master/src/tools/Scanner.jlex)

### J-ISIS (https://github.com/J-ISIS)

  * [SchScanner.flex](https://github.com/J-ISIS/jisis/blob/master/Search%20Engine/src/org/unesco/jisis/core/searchengine/SchScanner.flex)

### RSyntaxTextArea (http://fifesoft.com/rsyntaxtextarea/)

Look for *.flex files: 

  * http://svn.fifesoft.com/viewvc-1.0.5/bin/cgi/viewvc.cgi/RSyntaxTextArea/trunk/src/org/fife/ui/rsyntaxtextarea/modes/?root=RSyntaxTextArea 

### JAMWiki (http://jamwiki.org)

Look for *.jflex files: 

  * https://sourceforge.net/p/jamwiki/svn/HEAD/tree/wiki/trunk/jamwiki-core/src/main/jflex/

### OstermillerUtil Java Utilities (http://ostermiller.org/utils/)

  * UberProperties lexer: [PropertiesLexer.lex](http://ostermiller.org/utils/PropertiesLexer.lex.html) 

### OpenGrok (http://opengrok.github.io/OpenGrok/)

  * [All .lex files in project](https://github.com/OpenGrok/OpenGrok/search?l=Lex&q=extension%3Alex&type=Code&utf8=%E2%9C%93)

Alternatively look in each (sub)directory for *.lex files:
 
  * https://github.com/OpenGrok/OpenGrok/tree/master/src/org/opensolaris/opengrok/analysis/
  * https://github.com/OpenGrok/OpenGrok/tree/master/src/org/opensolaris/opengrok/search/context/ 


## Articles and examples

### Article: "Converting MIF to XML - Java Version"

  * [Article](http://qnot.org/2007/02/01/converting-mif-to-xml---java-version/)

### Article: "Handling Uncommon File Formats - Introducing Lexers"

  * See .zip file from link "in this file": http://www.javaranch.com/journal/2008/04/Journal200804.jsp#a4 

### Article: "Analizador léxico, sintáctico y semántico con JFlex y CUP"

  * http://crysol.org/es/node/819 