Below is a list of known JFlex scanner specifications that are not included in JFlex's source tree. 
  
### Lucene (http://lucene.apache.org/core)

  * http://svn.apache.org/repos/asf/lucene/dev/trunk/lucene/analysis/common/src/java/org/apache/lucene/analysis/standard/StandardTokenizerImpl.jflex
  * http://svn.apache.org/repos/asf/lucene/dev/trunk/lucene/analysis/common/src/java/org/apache/lucene/analysis/standard/UAX29URLEmailTokenizerImpl.jflex
  * http://svn.apache.org/repos/asf/lucene/dev/trunk/lucene/analysis/common/src/java/org/apache/lucene/analysis/standard/ClassicTokenizerImpl.jflex
  * http://svn.apache.org/repos/asf/lucene/dev/trunk/lucene/analysis/common/src/java/org/apache/lucene/analysis/charfilter/HTMLStripCharFilter.jflex

### idea-jflex (https://github.com/jflex-de/idea-jflex/)

  * https://github.com/jflex-de/idea-jflex/blob/master/src/org/intellij/lang/jflex/lexer/JFlex.flex

### JetBrains IntelliJ IDEA Community Edition (http://www.jetbrains.org/)

  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=java/java-impl/src/com/intellij/spi/parsing/_SPILexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=java/java-psi-impl/src/com/intellij/lang/java/lexer/_JavaDocLexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=java/java-psi-impl/src/com/intellij/lang/java/lexer/_JavaLexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=platform/lang-impl/src/com/intellij/codeInsight/template/impl/TemplateTextLexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=platform/lang-impl/src/com/intellij/codeInsight/template/impl/_MacroLexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=platform/lang-impl/src/com/intellij/ide/fileTemplates/impl/FileTemplateTextLexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=platform/lang-impl/src/com/intellij/psi/search/scope/packageSet/lexer/_ScopesLexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=plugins/groovy/groovy-psi/src/org/jetbrains/plugins/groovy/lang/groovydoc/lexer/gdoc.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=plugins/groovy/groovy-psi/src/org/jetbrains/plugins/groovy/lang/lexer/groovy.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=plugins/properties/src/com/intellij/lang/properties/parsing/Properties.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=plugins/tasks/tasks-core/jira/src/com/intellij/tasks/jira/jql/JqlLexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=plugins/xpath/xpath-lang/src/org/intellij/lang/xpath/xpath-lexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=python/rest/src/com/jetbrains/rest/lexer/rest.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=python/src/com/jetbrains/python/buildout/config/lexer/buildout.cfg.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=python/src/com/jetbrains/python/lexer/Python.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=python/src/com/jetbrains/python/psi/types/PyType.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=RegExpSupport/src/org/intellij/lang/regexp/regexp-lexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=xml/xml-psi-impl/src/com/intellij/lexer/_DtdLexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=xml/xml-psi-impl/src/com/intellij/lexer/_HtmlLexer.flex;hb=master
  * http://git.jetbrains.org/?p=idea/community.git;a=blob_plain;f=xml/xml-psi-impl/src/com/intellij/lexer/_XmlLexer.flex;hb=master

### json-simple parser (https://github.com/fangyidong/json-simple)

  * https://github.com/fangyidong/json-simple/blob/master/doc/json.lex

### Schedulix (https://github.com/schedulix/schedulix)

  * https://github.com/schedulix/schedulix/blob/master/src/server/parser/cmdline/CmdLineScanner.jlex
  * https://github.com/schedulix/schedulix/blob/master/src/server/parser/Scanner.jlex
  * https://github.com/schedulix/schedulix/blob/master/src/server/parser/triggerexpr/ExprScanner.jlex
  * https://github.com/schedulix/schedulix/blob/master/src/shell/MiniScanner.jlex
  * https://github.com/schedulix/schedulix/blob/master/src/tools/MiniParse.jlex
  * https://github.com/schedulix/schedulix/blob/master/src/tools/Scanner.jlex

### Jsyntaxpane (http://code.google.com/p/jsyntaxpane/)

Look for *.flex files: 

  * http://code.google.com/p/jsyntaxpane/source/browse/trunk/src/main/jflex/jsyntaxpane/lexers/ 

### J-ISIS (http://kenai.com/projects/j-isis)

  * This one seems to have disappeared after revision 68: http://kenai.com/projects/j-isis/sources/subversion/content/jisis-core/src/org/unesco/jisis/corelib/pft/FmtScanner.flex?rev=68 
  * http://kenai.com/projects/j-isis/sources/subversion/content/Search%20Engine/src/org/unesco/jisis/core/searchengine/SchScanner.flex 

### RSyntaxTextArea (http://fifesoft.com/rsyntaxtextarea/)

Look for *.flex files: 

  * http://svn.fifesoft.com/viewvc-1.0.5/bin/cgi/viewvc.cgi/RSyntaxTextArea/trunk/src/org/fife/ui/rsyntaxtextarea/modes/?root=RSyntaxTextArea 

### JAMWiki (http://jamwiki.org)

Look for *.jflex files: 

  * https://sourceforge.net/p/jamwiki/svn/HEAD/tree/wiki/trunk/jamwiki-core/src/main/jflex/

### Arboreal XML browser (http://archimedes.fas.harvard.edu/arboreal/)

  * Several JFlex scanner specifications (*.lex files) are included in the source code tar.gz, in the root of the tree. 

### OstermillerUtil Java Utilities (http://ostermiller.org/utils/)

  * UberProperties lexer: http://ostermiller.org/utils/PropertiesLexer.lex.html 

### OpenGrok (http://opengrok.github.io/OpenGrok/)

Look in each (sub)directory for *.lex files:
 
  * https://github.com/OpenGrok/OpenGrok/tree/master/src/org/opensolaris/opengrok/analysis/
  * https://github.com/OpenGrok/OpenGrok/tree/master/src/org/opensolaris/opengrok/search/context/ 

### Weka (http://www.cs.waikato.ac.nz/ml/weka/)

  * https://svn.cms.waikato.ac.nz/svn/weka/trunk/weka/src/main/java/weka/core/json/Scanner.jflex 
  * https://svn.cms.waikato.ac.nz/svn/weka/trunk/weka/src/main/java/weka/core/mathematicalexpression/Scanner.jflex 
  * https://svn.cms.waikato.ac.nz/svn/weka/trunk/weka/src/main/java/weka/filters/unsupervised/instance/subsetbyexpression/Scanner.jflex 

### Article: "Converting MIF to XML - Java Version"

  * http://left.subtree.org/2007/01/31/converting-mif-to-xml-java-version/ 

### Article: "Handling Uncommon File Formats - Introducing Lexers"

  * See .zip file from link "in this file": http://www.javaranch.com/journal/2008/04/Journal200804.jsp#a4 

### Article: "Analizador léxico, sintáctico y semántico con JFlex y CUP"

  * http://crysol.org/es/node/819 