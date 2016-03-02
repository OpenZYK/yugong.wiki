<div class="iteye-blog-content-contain" style="font-size: 14px;">
<div class="panelMacro">
<table class="tipMacro">
<tbody>
<tr>
<td>
<ul>
<li>性能测试</li>
<ul>
<li>全量测试</li>
<ul>
<li>场景1 (单主键，大文本字段，存在blob/clob,
平均大小2.1KB，支持断点模式)</li>
<li>场景2 (多主键，普通类型，平均大小100B，不支持断点模式)</li>
<li>场景3 (单主键，普通类型，平均大小100B，支持断点模式)</li>
<li>场景4 (普通类型，平均大小2.1KB，支持/不支持断点模式)</li>
</ul>
<li>增量测试</li>
<ul>
<li>场景1 (单主键，大文本字段，存在blob/clob, 平均大小2.1KB)</li>
<li>场景2 (普通类型，平均大小100B)</li>
<li>场景3 (单主键，平均大小100B)</li>
<li>场景4 (普通类型，平均大小2.1KB)</li>
</ul>
</ul>
<li>稳定性测试</li>
</ul>
</td>
</tr>
</tbody>
</table>
</div>
<h1>性能测试</h1>
<p>测试机器：</p>
<div class="table-wrap">机器型号
<table class="confluenceTable">
<tbody>
<tr>
<td class="confluenceTd">oracle</td>
<td class="confluenceTd">CPU:E2630 96GB MEM, SATA 12*2T</td>
</tr>
<tr>
<td class="confluenceTd">mysql</td>
<td class="confluenceTd">CPU:L5630 48GB MEM, SATA 2T</td>
</tr>
</tbody>
</table>
</div>
<p>愚公任务运行机器测试中部署在mysql机器上.</p>
<p>测试计划：</p>
<ol>
<li>常见字段测试(主要包括：number,varchar,char,date,clob,blob)</li>
<li>针对不同主键的表(主要包括：单主键，多主键，不同主键类型，数字/字符等)</li>
<li>数据平均大小不同 (主要包括：100B/2KB)</li>
<li>全量/增量测试</li>
</ol>
<h2>全量测试</h2>
<h3>场景1
(单主键，大文本字段，存在blob/clob, 平均大小2.1KB，支持断点模式)</h3>
<pre >create table test_all_one_pk
(
    id NUMBER(11)  ,
    name varchar2(32) ,
    alias_name  char(32) default ' ' not null,
    amount number(11,2),
    score  number(20),
    text_b blob,
    text_c clob,
    gmt_create date not null,
    gmt_modified date not null,
    CONSTRAINT test_all_one_pk_id  PRIMARY   KEY (id)
);</pre>
<h3>测试结果：</h3>
<pre 
class="java">总记录数:2610000,统计记录数:5000,数据同步TPS:115,最长时间:9736,最小时间:8161,平均时间:8658</pre>
<h3>场景2
(多主键，普通类型，平均大小100B，不支持断点模式)</h3>
<pre >create table test_all_two_pk
(
    id NUMBER(11)  ,
    name varchar2(32) ,
    alias_name  char(32) default ' ' not null,
    amount number(11,2),
    score  number(20),
    gmt_create date not null,
    gmt_modified date not null,
    CONSTRAINT test_all_two_pk_id  PRIMARY   KEY (id,name)
);</pre>
<h3>测试结果：</h3>
<pre 
class="java">总记录数:2689614,采样记录数:5000,同步TPS:30388,最长时间:264,最小时间:15,平均时间:23</pre>
<h3>场景3
(单主键，普通类型，平均大小100B，支持断点模式)</h3>
<pre >create table test_all_small_data
(
    id NUMBER(11)  ,
    name varchar2(32) ,
    alias_name  char(32) default ' ' not null,
    amount number(11,2),
    score  number(20),
    gmt_create date not null,
    gmt_modified date not null,
    CONSTRAINT test_all_small_data_id  PRIMARY   KEY (id)
);</pre>
<h3>测试结果：</h3>
<div class="code panel">
<div class="codeContent panelContent">
<div id="highlighter_838552" class="syntaxhighlighter nogutter  java">
<pre 
class="java">总记录数:180000,采样记录数:5000,同步TPS:4681,最长时间:215,最小时间:212,平均时间:213</pre></div>
</div>
</div>
<h3>场景4
(普通类型，平均大小2.1KB，支持/不支持断点模式)</h3>
<pre >create table test_all_large_data
(
    id NUMBER(11)  ,
    name varchar2(32) ,
    alias_name  char(32) default ' ' not null,
    amount number(11,2),
    score  number(20),
    text_b varchar(1024),
    text_c varchar(1024),
    gmt_create date not null,
    gmt_modified date not null,
    CONSTRAINT test_all_large_data_id  PRIMARY   KEY (id)
);</pre>
<p>测试结果：</p>
<div class="code panel">
<div class="codeHeader panelHeader">
<ul>
<li>支持断点模式<strong style="line-height: 1.5;"><br /></strong>
<pre 
class="java">总记录数:83207,采样记录数:83207,同步TPS:2827,最长时间:507,最小时间:79,平均时间:350</pre>
</li>
<li>不支持断点模式<strong style="line-height: 1.5;"><br /></strong>
<pre 
class="java">总记录数:83207,采样记录数:83207,同步TPS:9130,最长时间:541,最小时间:20,平均时间:108</pre>
</li>
</ul>
</div>
</div>
<h2>增量测试</h2>
<h3>场景1
(单主键，大文本字段，存在blob/clob, 平均大小2.1KB)</h3>
<div class="code panel">
<div class="codeHeader
panelHeader"><strong>反查线程数20的结果,每批1000条</strong></div>
<div class="codeContent panelContent">
<div id="highlighter_71548" class="syntaxhighlighter nogutter  java">
<pre 
class="java">总记录数:85000,采样记录数:5000,同步TPS:1073,最长时间:1001,最小时间:828,平均时间:931</pre>
</div>
</div>
</div>
<h3>场景2
(普通类型，平均大小100B)</h3>
<div class="code panel">
<div class="codeHeader
panelHeader"><strong>反查线程数10的结果,每批1000条</strong></div>
<div class="codeContent panelContent">
<div id="highlighter_141437" class="syntaxhighlighter nogutter  java">
<pre 
class="java">总记录数:84944,采样记录数:5000,同步TPS:1530,最长时间:694,最小时间:602,平均时间:653</pre>
</div>
</div>
</div>
<div class="code panel">
<div class="codeHeader
panelHeader"><strong>反查线程数15的结果,每批2000条</strong></div>
<div class="codeContent panelContent">
<div id="highlighter_353970" class="syntaxhighlighter nogutter  java">
<pre 
class="java">总记录数:40000,采样记录数:10000,同步TPS:1811,最长时间:1170,最小时间:1013,平均时间:1104</pre>
</div>
</div>
</div>
<div class="code panel">
<div class="codeHeader
panelHeader"><strong>反查线程数20的结果,每批2000条</strong></div>
<div class="codeContent panelContent">
<div id="highlighter_700940" class="syntaxhighlighter nogutter  java">
<pre 
class="java">总记录数:99207,采样记录数:10000,同步TPS:2081,最长时间:1013,最小时间:897,平均时间:960</pre>
</div>
</div>
</div>
<div class="code panel">
<div class="codeHeader
panelHeader"><strong>反查线程数30的结果,每批1000条</strong></div>
<div class="codeHeader panelHeader">
<pre 
class="java">总记录数:35000,采样记录数:5000,同步TPS:2102,最长时间:487,最小时间:468,平均时间:475</pre>
</div>
</div>
<div class="code panel">
<div class="codeHeader
panelHeader"><strong>反查线程数30的结果,每批2000条</strong></div>
<div class="codeHeader panelHeader">
<pre 
class="java">总记录数:70000,采样记录数:10000,同步TPS:2185,最长时间:932,最小时间:892,平均时间:915</pre>
</div>
</div>
<h3>场景3
(单主键，平均大小100B)</h3>
<div class="code panel">
<div class="codeHeader
panelHeader"><strong>反查线程数20的结果,每批1000条</strong></div>
<div class="codeHeader panelHeader">
<pre 
class="java">总记录数:80000,采样记录数:5000,同步TPS:2065,最长时间:540,最小时间:436,平均时间:484</pre>
</div>
</div>
<div class="code panel">
<div class="codeHeader
panelHeader"><strong>反查线程数20的结果,每批2000条</strong></div>
<div class="codeContent panelContent">
<div id="highlighter_287422" class="syntaxhighlighter nogutter  java">
<pre 
class="java">总记录数:80000,采样记录数:10000,同步TPS:2093,最长时间:996,最小时间:928,平均时间:955</pre>
</div>
</div>
</div>
<h3>场景4
(普通类型，平均大小2.1KB)</h3>
<div class="code panel">
<div class="codeHeader
panelHeader"><strong>反查线程数20的结果,每批1000条</strong></div>
<div class="codeContent panelContent">
<div id="highlighter_737492" class="syntaxhighlighter nogutter  java">
<pre 
class="java">总记录数:85000,采样记录数:5000,同步TPS:2075,最长时间:503,最小时间:436,平均时间:481</pre>
</div>
</div>
</div>
<hr />
<h1 class="panelMacro">性能测试总结</h1>
<div class="panelMacro">
<ul>
<li>每批大小1000和2000区别不大，线程数20~30 tps变化不大.
建议配置为每批大小1000，extractor/applier线程数为20.</li>
<li>100B大小，增量同步平均在2000tps左右，全量同步(select id&gt;? and
rownum&lt;=xxx模式,支持断点)平均5000tps，全量同步(select(*)模式,不支持断点)平均30000tps</li>
<li>2KB大小，增量同步平均在2000tps左右，全量同步(select id&gt;? and
rownum&lt;=xxx模式,支持断点)平均为2800tps，全量同步(select
/<strong>+parallel(t)</strong>/ (*)模式,不支持断点)平均9000tps.</li>
<li>带blob/clob类型，2KB大小全量同步100tps，增量同步1000tps，增量比全量快的原因，主要是增量采用了多线程拉取。与不带blob/clob相比，全量为其1/20，增量为其1/2.</li>
</ul>
</div>
<h1>稳定性测试</h1>
<p>测试方式：源库按照特定200tps频率持续造数据(I/U/D比例为10:10:1),持续运行48小时，监控整个运行状态.<br
/>测试结果：总共同步3000w记录变更，整个jvm无内存泄漏，同步无中断，数据对比全通过</p>
</div>