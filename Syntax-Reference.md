# Syntax Reference

This briefly describes the concrete syntax of Jasmin programs

<span id="var">var:</span>

<img src="diagram/var.png" width="101" height="37" />

<div class="ebnf">

`                                `

<div>

[var](#var "var")      ::= [NID](#NID "NID")

</div>

</div>

referenced by:

-   [annot_pvardecl](#annot_pvardecl "annot_pvardecl")
-   [pexpr_r](#pexpr_r "pexpr_r")
-   [pfunbody](#pfunbody "pfunbody")
-   [pinstr_r](#pinstr_r "pinstr_r")
-   [plvalue_r](#plvalue_r "plvalue_r")

  

<span id="keyword">keyword:</span>

<img src="diagram/keyword.png" width="163" height="169" />

<div class="ebnf">

`                                `

<div>

[keyword](#keyword "keyword")  ::= 'inline'

</div>

<div>

           \| 'export'

</div>

<div>

           \| 'reg'

</div>

<div>

           \| 'stack'

</div>

</div>

referenced by:

-   [annotationlabel](#annotationlabel "annotationlabel")
-   [simple_attribute](#simple_attribute "simple_attribute")

  

<span id="annotationlabel">annotationlabel:</span>

<img src="diagram/annotationlabel.png" width="171" height="125" />

<div class="ebnf">

`                                `

<div>

[annotationlabel](#annotationlabel "annotationlabel")

</div>

<div>

         ::= [NID](#NID "NID")

</div>

<div>

           \| [keyword](#keyword "keyword")

</div>

<div>

           \| 'string'

</div>

</div>

referenced by:

-   [annotation](#annotation "annotation")

  

<span id="int">int:</span>

<img src="diagram/int.png" width="185" height="69" />

<div class="ebnf">

`                                `

<div>

[int](#int "int")      ::= '-'? [INT](#INT "INT")

</div>

</div>

referenced by:

-   [simple_attribute](#simple_attribute "simple_attribute")

  

<span id="simple_attribute">simple_attribute:</span>

<img src="diagram/simple_attribute.png" width="171" height="213" />

<div class="ebnf">

`                                `

<div>

[simple_attribute](#simple_attribute "simple_attribute")

</div>

<div>

         ::= [int](#int "int")

</div>

<div>

           \| [NID](#NID "NID")

</div>

<div>

           \| 'string'

</div>

<div>

           \| [keyword](#keyword "keyword")

</div>

<div>

           \| [utype](#utype "utype")

</div>

</div>

referenced by:

-   [attribute](#attribute "attribute")

  

<span id="attribute">attribute:</span>

<img src="diagram/attribute.png" width="345" height="81" />

<div class="ebnf">

`                                `

<div>

[attribute](#attribute "attribute")

</div>

<div>

         ::= '=' (
[simple_attribute](#simple_attribute "simple_attribute") \| '{'
[struct_annot](#struct_annot "struct_annot") '}' )

</div>

</div>

referenced by:

-   [annotation](#annotation "annotation")

  

<span id="annotation">annotation:</span>

<img src="diagram/annotation.png" width="313" height="69" />

<div class="ebnf">

`                                `

<div>

[annotation](#annotation "annotation")

</div>

<div>

         ::= [annotationlabel](#annotationlabel "annotationlabel")
[attribute](#attribute "attribute")?

</div>

</div>

referenced by:

-   [struct_annot](#struct_annot "struct_annot")
-   [top_annotation](#top_annotation "top_annotation")

  

<span id="struct_annot">struct_annot:</span>

<img src="diagram/struct_annot.png" width="227" height="97" />

<div class="ebnf">

`                                `

<div>

[struct_annot](#struct_annot "struct_annot")

</div>

<div>

         ::= ( [annotation](#annotation "annotation") ( ','
[annotation](#annotation "annotation") )\* )?

</div>

</div>

referenced by:

-   [attribute](#attribute "attribute")
-   [implicites](#implicites "implicites")
-   [top_annotation](#top_annotation "top_annotation")

  

<span id="top_annotation">top_annotation:</span>

<img src="diagram/top_annotation.png" width="341" height="81" />

<div class="ebnf">

`                                `

<div>

[top_annotation](#top_annotation "top_annotation")

</div>

<div>

         ::= '#' ( [annotation](#annotation "annotation") \| '\['
[struct_annot](#struct_annot "struct_annot") '\]' )

</div>

</div>

referenced by:

-   [annotations](#annotations "annotations")

  

<span id="annotations">annotations:</span>

<img src="diagram/annotations.png" width="217" height="57" />

<div class="ebnf">

`                                `

<div>

[annotations](#annotations "annotations")

</div>

<div>

         ::= [top_annotation](#top_annotation "top_annotation")\*

</div>

</div>

referenced by:

-   [annot_pvardecl](#annot_pvardecl "annot_pvardecl")
-   [annot_stor_type](#annot_stor_type "annot_stor_type")
-   [pfundef](#pfundef "pfundef")
-   [pinstr](#pinstr "pinstr")

  

<span id="utype">utype:</span>

<img src="diagram/utype.png" width="155" height="257" />

<div class="ebnf">

`                                `

<div>

[utype](#utype "utype")    ::= 'u8'

</div>

<div>

           \| 'u16'

</div>

<div>

           \| 'u32'

</div>

<div>

           \| 'u64'

</div>

<div>

           \| 'u128'

</div>

<div>

           \| 'u256'

</div>

</div>

referenced by:

-   [arr_access_i](#arr_access_i "arr_access_i")
-   [pexpr_r](#pexpr_r "pexpr_r")
-   [plvalue_r](#plvalue_r "plvalue_r")
-   [ptype_r](#ptype_r "ptype_r")
-   [simple_attribute](#simple_attribute "simple_attribute")

  

<span id="ptype_r">ptype_r:</span>

<img src="diagram/ptype_r.png" width="363" height="157" />

<div class="ebnf">

`                                `

<div>

[ptype_r](#ptype_r "ptype_r")  ::= 'bool'

</div>

<div>

           \| 'int'

</div>

<div>

           \| [utype](#utype "utype") ( '\[' [pexpr](#pexpr "pexpr")
'\]' )?

</div>

</div>

referenced by:

-   [ptype](#ptype "ptype")

  

<span id="ptype">ptype:</span>

<img src="diagram/ptype.png" width="127" height="37" />

<div class="ebnf">

`                                `

<div>

[ptype](#ptype "ptype")    ::= [ptype_r](#ptype_r "ptype_r")

</div>

</div>

referenced by:

-   [pglobal](#pglobal "pglobal")
-   [pparam](#pparam "pparam")
-   [stor_type](#stor_type "stor_type")

  

<span id="swsize">swsize:</span>

<img src="diagram/swsize.png" width="129" height="37" />

<div class="ebnf">

`                                `

<div>

[swsize](#swsize "swsize")   ::= [SWSIZE](#SWSIZE "SWSIZE")

</div>

</div>

referenced by:

-   [cast](#cast "cast")
-   [castop1](#castop1 "castop1")

  

<span id="svsize">svsize:</span>

<img src="diagram/svsize.png" width="125" height="37" />

<div class="ebnf">

`                                `

<div>

[svsize](#svsize "svsize")   ::= [SVSIZE](#SVSIZE "SVSIZE")

</div>

</div>

referenced by:

-   [castop1](#castop1 "castop1")
-   [pexpr_r](#pexpr_r "pexpr_r")

  

<span id="castop1">castop1:</span>

<img src="diagram/castop1.png" width="161" height="81" />

<div class="ebnf">

`                                `

<div>

[castop1](#castop1 "castop1")  ::= [swsize](#swsize "swsize")

</div>

<div>

           \| [svsize](#svsize "svsize")

</div>

</div>

referenced by:

-   [castop](#castop "castop")

  

<span id="castop">castop:</span>

<img src="diagram/castop.png" width="169" height="57" />

<div class="ebnf">

`                                `

<div>

[castop](#castop "castop")   ::= [castop1](#castop1 "castop1")?

</div>

</div>

referenced by:

-   [peqop](#peqop "peqop")
-   [pexpr_r](#pexpr_r "pexpr_r")

  

<span id="cast">cast:</span>

<img src="diagram/cast.png" width="161" height="81" />

<div class="ebnf">

`                                `

<div>

[cast](#cast "cast")     ::= 'int'

</div>

<div>

           \| [swsize](#swsize "swsize")

</div>

</div>

referenced by:

-   [pexpr_r](#pexpr_r "pexpr_r")

  

<span id="prim">prim:</span>

<img src="diagram/prim.png" width="151" height="37" />

<div class="ebnf">

`                                `

<div>

[prim](#prim "prim")     ::= '#' [NID](#NID "NID")

</div>

</div>

referenced by:

-   [pexpr_r](#pexpr_r "pexpr_r")

  

<span id="arr_access_len">arr_access_len:</span>

<img src="diagram/arr_access_len.png" width="159" height="37" />

<div class="ebnf">

`                                `

<div>

[arr_access_len](#arr_access_len "arr_access_len")

</div>

<div>

         ::= ':' [pexpr](#pexpr "pexpr")

</div>

</div>

referenced by:

-   [arr_access_i](#arr_access_i "arr_access_i")

  

<span id="arr_access_i">arr_access_i:</span>

<img src="diagram/arr_access_i.png" width="407" height="69" />

<div class="ebnf">

`                                `

<div>

[arr_access_i](#arr_access_i "arr_access_i")

</div>

<div>

         ::= [utype](#utype "utype")? [pexpr](#pexpr "pexpr")
[arr_access_len](#arr_access_len "arr_access_len")?

</div>

</div>

referenced by:

-   [arr_access](#arr_access "arr_access")

  

<span id="arr_access">arr_access:</span>

<img src="diagram/arr_access.png" width="335" height="69" />

<div class="ebnf">

`                                `

<div>

[arr_access](#arr_access "arr_access")

</div>

<div>

         ::= '.'? '\[' [arr_access_i](#arr_access_i "arr_access_i") '\]'

</div>

</div>

referenced by:

-   [pexpr_r](#pexpr_r "pexpr_r")
-   [plvalue_r](#plvalue_r "plvalue_r")

  

<span id="pexpr_r">pexpr_r:</span>

<img src="diagram/pexpr_r.png" width="645" height="1635" />

<div class="ebnf">

`                                `

<div>

[pexpr_r](#pexpr_r "pexpr_r")  ::= [var](#var "var") (
[arr_access](#arr_access "arr_access") \| '(' ( [pexpr](#pexpr "pexpr")
( ',' [pexpr](#pexpr "pexpr") )\* )? ')' )?

</div>

<div>

           \| 'true'

</div>

<div>

           \| 'false'

</div>

<div>

           \| [INT](#INT "INT")

</div>

<div>

           \| ( '(' [utype](#utype "utype") ')' )? '\['
[var](#var "var") ( ( '+' \| '-' ) [pexpr](#pexpr "pexpr") )? '\]'

</div>

<div>

           \| '(' ( [svsize](#svsize "svsize") ')' '\['
[pexpr](#pexpr "pexpr") ( ',' [pexpr](#pexpr "pexpr") )\* '\]' \|
[cast](#cast "cast") ')' [pexpr](#pexpr "pexpr") \|
[pexpr](#pexpr "pexpr") ')' )

</div>

<div>

           \| ( ( '!' \| '-' ) [castop](#castop "castop") \|
[pexpr](#pexpr "pexpr") ( '&&' \| '!!' \| ( '+' \| '-' \| '\*' \| '/' \|
'%' \| '&' \| '\|' \| '^' \| '\<\<' \| '>\>\[su\]?' \| '==' \| '!=' \|
'\<\[su\]?' \| '\<=\[su\]?' \| '>\[su\]?' \| '>=\[su\]?' )
[castop](#castop "castop") \| '?' [pexpr](#pexpr "pexpr") ':' ) )
[pexpr](#pexpr "pexpr")

</div>

<div>

           \| [prim](#prim "prim") '(' ( [pexpr](#pexpr "pexpr") ( ','
[pexpr](#pexpr "pexpr") )\* )? ')'

</div>

</div>

referenced by:

-   [pexpr](#pexpr "pexpr")

  

<span id="pexpr">pexpr:</span>

<img src="diagram/pexpr.png" width="127" height="37" />

<div class="ebnf">

`                                `

<div>

[pexpr](#pexpr "pexpr")    ::= [pexpr_r](#pexpr_r "pexpr_r")

</div>

</div>

referenced by:

-   [arr_access_i](#arr_access_i "arr_access_i")
-   [arr_access_len](#arr_access_len "arr_access_len")
-   [pexpr_r](#pexpr_r "pexpr_r")
-   [pgexpr](#pgexpr "pgexpr")
-   [pinstr_r](#pinstr_r "pinstr_r")
-   [plvalue_r](#plvalue_r "plvalue_r")
-   [pparam](#pparam "pparam")
-   [ptype_r](#ptype_r "ptype_r")

  

<span id="peqop">peqop:</span>

<img src="diagram/peqop.png" width="347" height="377" />

<div class="ebnf">

`                                `

<div>

[peqop](#peqop "peqop")    ::= ( ( '+' \| '-' \| '\*' \| '>\>\[su\]?' \|
'\<\<' \| '&' \| '^' \| '\|' ) [castop](#castop "castop") )? '='

</div>

</div>

referenced by:

-   [pinstr_r](#pinstr_r "pinstr_r")

  

<span id="plvalue_r">plvalue_r:</span>

<img src="diagram/plvalue_r.png" width="645" height="233" />

<div class="ebnf">

`                                `

<div>

[plvalue_r](#plvalue_r "plvalue_r")

</div>

<div>

         ::= '\_'

</div>

<div>

           \| [var](#var "var") [arr_access](#arr_access "arr_access")?

</div>

<div>

           \| ( '(' [utype](#utype "utype") ')' )? '\['
[var](#var "var") ( ( '+' \| '-' ) [pexpr](#pexpr "pexpr") )? '\]'

</div>

</div>

referenced by:

-   [plvalue](#plvalue "plvalue")

  

<span id="plvalue">plvalue:</span>

<img src="diagram/plvalue.png" width="137" height="37" />

<div class="ebnf">

`                                `

<div>

[plvalue](#plvalue "plvalue")  ::= [plvalue_r](#plvalue_r "plvalue_r")

</div>

</div>

referenced by:

-   [plvalues](#plvalues "plvalues")

  

<span id="implicites">implicites:</span>

<img src="diagram/implicites.png" width="301" height="37" />

<div class="ebnf">

`                                `

<div>

[implicites](#implicites "implicites")

</div>

<div>

         ::= '?' '{' [struct_annot](#struct_annot "struct_annot") '}'

</div>

</div>

referenced by:

-   [plvalues](#plvalues "plvalues")

  

<span id="plvalues">plvalues:</span>

<img src="diagram/plvalues.png" width="427" height="191" />

<div class="ebnf">

`                                `

<div>

[plvalues](#plvalues "plvalues") ::= '(' [plvalue](#plvalue "plvalue") (
',' [plvalue](#plvalue "plvalue") )\* ')'

</div>

<div>

           \| ( [plvalue](#plvalue "plvalue") \|
[implicites](#implicites "implicites") ) ( ','
[plvalue](#plvalue "plvalue") )\*

</div>

</div>

referenced by:

-   [pinstr_r](#pinstr_r "pinstr_r")

  

<span id="pinstr_r">pinstr_r:</span>

<img src="diagram/pinstr_r.png" width="675" height="541" />

<div class="ebnf">

`                                `

<div>

[pinstr_r](#pinstr_r "pinstr_r") ::= ( 'ArrayInit' '(' [var](#var "var")
')' \| ( [plvalues](#plvalues "plvalues") [peqop](#peqop "peqop")
[pexpr](#pexpr "pexpr") \| [var](#var "var") '(' (
[pexpr](#pexpr "pexpr") ( ',' [pexpr](#pexpr "pexpr") )\* )? ')' ) (
'if' [pexpr](#pexpr "pexpr") )? \| [stor_type](#stor_type "stor_type")
[var](#var "var") ( ','? [var](#var "var") )\* ) ';'

</div>

<div>

           \| ( 'if' [pexpr](#pexpr "pexpr") (
[pblock](#pblock "pblock") 'else' )? \| 'for' [var](#var "var") '='
[pexpr](#pexpr "pexpr") ( 'to' \| 'downto' ) [pexpr](#pexpr "pexpr") )
[pblock](#pblock "pblock")

</div>

<div>

           \| 'while' [pblock](#pblock "pblock")? '('
[pexpr](#pexpr "pexpr") ')' [pblock](#pblock "pblock")?

</div>

</div>

referenced by:

-   [pinstr](#pinstr "pinstr")

  

<span id="pinstr">pinstr:</span>

<img src="diagram/pinstr.png" width="245" height="37" />

<div class="ebnf">

`                                `

<div>

[pinstr](#pinstr "pinstr")   ::=
[annotations](#annotations "annotations")
[pinstr_r](#pinstr_r "pinstr_r")

</div>

</div>

referenced by:

-   [pblock_r](#pblock_r "pblock_r")
-   [pfunbody](#pfunbody "pfunbody")

  

<span id="pblock_r">pblock_r:</span>

<img src="diagram/pblock_r.png" width="251" height="71" />

<div class="ebnf">

`                                `

<div>

[pblock_r](#pblock_r "pblock_r") ::= '{' [pinstr](#pinstr "pinstr")\*
'}'

</div>

</div>

referenced by:

-   [pblock](#pblock "pblock")

  

<span id="pblock">pblock:</span>

<img src="diagram/pblock.png" width="133" height="37" />

<div class="ebnf">

`                                `

<div>

[pblock](#pblock "pblock")   ::= [pblock_r](#pblock_r "pblock_r")

</div>

</div>

referenced by:

-   [pinstr_r](#pinstr_r "pinstr_r")

  

<span id="stor_type">stor_type:</span>

<img src="diagram/stor_type.png" width="203" height="37" />

<div class="ebnf">

`                                `

<div>

[stor_type](#stor_type "stor_type")

</div>

<div>

         ::= [storage](#storage "storage") [ptype](#ptype "ptype")

</div>

</div>

referenced by:

-   [annot_pvardecl](#annot_pvardecl "annot_pvardecl")
-   [annot_stor_type](#annot_stor_type "annot_stor_type")
-   [pinstr_r](#pinstr_r "pinstr_r")

  

<span id="annot_stor_type">annot_stor_type:</span>

<img src="diagram/annot_stor_type.png" width="255" height="37" />

<div class="ebnf">

`                                `

<div>

[annot_stor_type](#annot_stor_type "annot_stor_type")

</div>

<div>

         ::= [annotations](#annotations "annotations")
[stor_type](#stor_type "stor_type")

</div>

</div>

referenced by:

-   [pfundef](#pfundef "pfundef")

  

<span id="writable">writable:</span>

<img src="diagram/writable.png" width="155" height="81" />

<div class="ebnf">

`                                `

<div>

[writable](#writable "writable") ::= 'const'

</div>

<div>

           \| 'mut'

</div>

</div>

referenced by:

-   [pointer](#pointer "pointer")

  

<span id="pointer">pointer:</span>

<img src="diagram/pointer.png" width="229" height="69" />

<div class="ebnf">

`                                `

<div>

[pointer](#pointer "pointer")  ::= [writable](#writable "writable")?
'ptr'

</div>

</div>

referenced by:

-   [ptr](#ptr "ptr")

  

<span id="ptr">ptr:</span>

<img src="diagram/ptr.png" width="163" height="57" />

<div class="ebnf">

`                                `

<div>

[ptr](#ptr "ptr")      ::= [pointer](#pointer "pointer")?

</div>

</div>

referenced by:

-   [storage](#storage "storage")

  

<span id="storage">storage:</span>

<img src="diagram/storage.png" width="253" height="169" />

<div class="ebnf">

`                                `

<div>

[storage](#storage "storage")  ::= ( 'reg' \| 'stack' )
[ptr](#ptr "ptr")

</div>

<div>

           \| 'inline'

</div>

<div>

           \| 'global'

</div>

</div>

referenced by:

-   [stor_type](#stor_type "stor_type")

  

<span id="annot_pvardecl">annot_pvardecl:</span>

<img src="diagram/annot_pvardecl.png" width="355" height="53" />

<div class="ebnf">

`                                `

<div>

[annot_pvardecl](#annot_pvardecl "annot_pvardecl")

</div>

<div>

         ::= [annotations](#annotations "annotations")
[stor_type](#stor_type "stor_type") [var](#var "var")+

</div>

</div>

referenced by:

-   [pfundef](#pfundef "pfundef")

  

<span id="pfunbody">pfunbody:</span>

<img src="diagram/pfunbody.png" width="689" height="223" />

<div class="ebnf">

`                                `

<div>

[pfunbody](#pfunbody "pfunbody") ::= '{' [pinstr](#pinstr "pinstr")\* (
'return' ( '(' ( [var](#var "var") ( ',' [var](#var "var") )\* )? ')' \|
[var](#var "var") ( ',' [var](#var "var") )\* )? ';' )? '}'

</div>

</div>

referenced by:

-   [pfundef](#pfundef "pfundef")

  

<span id="call_conv">call_conv:</span>

<img src="diagram/call_conv.png" width="163" height="81" />

<div class="ebnf">

`                                `

<div>

[call_conv](#call_conv "call_conv")

</div>

<div>

         ::= 'export'

</div>

<div>

           \| 'inline'

</div>

</div>

referenced by:

-   [pfundef](#pfundef "pfundef")

  

<span id="pfundef">pfundef:</span>

<img src="diagram/pfundef.png" width="713" height="365" />

<div class="ebnf">

`                                `

<div>

[pfundef](#pfundef "pfundef")  ::=
[annotations](#annotations "annotations")
[call_conv](#call_conv "call_conv")? 'fn' [NID](#NID "NID") '(' (
[annot_pvardecl](#annot_pvardecl "annot_pvardecl") ( ','
[annot_pvardecl](#annot_pvardecl "annot_pvardecl") )\* )? ')' ( '->' (
'(' ( [annot_stor_type](#annot_stor_type "annot_stor_type") ( ','
[annot_stor_type](#annot_stor_type "annot_stor_type") )\* )? ')' \|
[annot_stor_type](#annot_stor_type "annot_stor_type") ( ','
[annot_stor_type](#annot_stor_type "annot_stor_type") )\* )? )?
[pfunbody](#pfunbody "pfunbody")

</div>

</div>

referenced by:

-   [top](#top "top")

  

<span id="pparam">pparam:</span>

<img src="diagram/pparam.png" width="429" height="37" />

<div class="ebnf">

`                                `

<div>

[pparam](#pparam "pparam")   ::= 'param' [ptype](#ptype "ptype")
[NID](#NID "NID") '=' [pexpr](#pexpr "pexpr") ';'

</div>

</div>

referenced by:

-   [top](#top "top")

  

<span id="pgexpr">pgexpr:</span>

<img src="diagram/pgexpr.png" width="291" height="125" />

<div class="ebnf">

`                                `

<div>

[pgexpr](#pgexpr "pgexpr")   ::= [pexpr](#pexpr "pexpr")

</div>

<div>

           \| '{' [pexpr](#pexpr "pexpr") ( ',' [pexpr](#pexpr "pexpr")
)\* '}'

</div>

</div>

referenced by:

-   [pglobal](#pglobal "pglobal")

  

<span id="pglobal">pglobal:</span>

<img src="diagram/pglobal.png" width="355" height="37" />

<div class="ebnf">

`                                `

<div>

[pglobal](#pglobal "pglobal")  ::= [ptype](#ptype "ptype")
[NID](#NID "NID") '=' [pgexpr](#pgexpr "pgexpr") ';'

</div>

</div>

referenced by:

-   [top](#top "top")

  

<span id="pexec">pexec:</span>

<img src="diagram/pexec.png" width="419" height="97" />

<div class="ebnf">

`                                `

<div>

[pexec](#pexec "pexec")    ::= 'exec' [NID](#NID "NID") '(' (
[range](#range "range") ( ',' [range](#range "range") )\* )? ')'

</div>

</div>

referenced by:

-   [top](#top "top")

  

<span id="range">range:</span>

<img src="diagram/range.png" width="203" height="37" />

<div class="ebnf">

`                                `

<div>

[range](#range "range")    ::= [INT](#INT "INT") ':' [INT](#INT "INT")

</div>

</div>

referenced by:

-   [pexec](#pexec "pexec")

  

<span id="from">from:</span>

<img src="diagram/from.png" width="173" height="37" />

<div class="ebnf">

`                                `

<div>

[from](#from "from")     ::= 'from' [NID](#NID "NID")

</div>

</div>

referenced by:

-   [prequire](#prequire "prequire")

  

<span id="prequire">prequire:</span>

<img src="diagram/prequire.png" width="355" height="85" />

<div class="ebnf">

`                                `

<div>

[prequire](#prequire "prequire") ::= [from](#from "from")? 'require'
'string'+

</div>

</div>

referenced by:

-   [top](#top "top")

  

<span id="top">top:</span>

<img src="diagram/top.png" width="173" height="213" />

<div class="ebnf">

`                                `

<div>

[top](#top "top")      ::= [pfundef](#pfundef "pfundef")

</div>

<div>

           \| [pparam](#pparam "pparam")

</div>

<div>

           \| [pglobal](#pglobal "pglobal")

</div>

<div>

           \| [pexec](#pexec "pexec")

</div>

<div>

           \| [prequire](#prequire "prequire")

</div>

</div>

referenced by:

-   [module\_](#module_ "module_")

  

<span id="module_">module\_:</span>

<img src="diagram/module_.png" width="243" height="115" />

<div class="ebnf">

`                                `

<div>

[module\_](#module_ "module_")  ::= [top](#top "top")\*
[EOF](#EOF "EOF")

</div>

<div>

           \| [error](#error "error")

</div>

</div>

no references

  

------------------------------------------------------------------------

|     |                                                                                                                                                                                                                |                                                                                                                                                                                                                         |
|-----|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     | ... generated by <a href="https://www.bottlecaps.de/rr/ui#expression" id="Railroad-Diagram-Generator" class="signature" title="https://www.bottlecaps.de/rr/ui#expression">RR - Railroad Diagram Generator</a> | <a href="https://www.bottlecaps.de/rr/ui#expression" id="Railroad-Diagram-Generator" title="https://www.bottlecaps.de/rr/ui#expression"><img src="diagram/Railroad-Diagram-Generator.png" width="16" height="16" /></a> |
