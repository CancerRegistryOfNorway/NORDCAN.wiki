<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>
<meta http-equiv="content-type" content="text/html; charset=ISO-8859-1">
<title>H:\NORDCAN\test\test_call_stata_nordcan_rs.R.html</title>
<meta name="Generator" content="Vim/8.1">
<meta name="plugin-version" content="vim8.1_v1">
<meta name="syntax" content="r">
<meta name="settings" content="use_css,pre_wrap,no_foldcolumn,prevent_copy=">
<meta name="colorscheme" content="ron">
<style type="text/css">
<!--
pre { white-space: pre-wrap; font-family: monospace; color: #00ffff; background-color: #000000; }
body { font-family: monospace; color: #00ffff; background-color: #000000; }
* { font-size: 1em; }
.PreProc { color: #eea9b8; }
.Comment { color: #00ff00; }
.Constant { color: #00ffff; font-weight: bold; }
.Special { color: #ffff00; }
.Identifier { color: #00ffff; }
.Statement { color: #add8e6; }
-->
</style>
</head>
<body>
<pre id='vimCodeElement'>

<span class="Comment">###############################################################</span>
<span class="Comment"># assumption OS MS WINDOWS</span>
<span class="Comment">#</span>
<span class="Comment"># Stata programs: stata_nordcan_rs.ado, stnet.ado, strs.ado</span>
<span class="Comment">#</span>
<span class="Comment"># input: a proper NORDCAN survival dataset (CSV UTF-8)</span>
<span class="Comment"># output: (CSV UTF-8)</span>
<span class="Comment">#</span>
<span class="Comment">###############################################################</span>

<span class="Comment"># set path to Stata exe file</span>

stata_path <span class="Statement">=</span> <span class="Constant">&quot;R:/STATA/&quot;</span>
stata_exe <span class="Statement">=</span> <span class="Constant">&quot;StataMP-64.exe&quot;</span>
stata_prog <span class="Statement">=</span> <span class="Identifier">paste</span><span class="Special">(</span>stata_path<span class="Special">,</span> stata_exe <span class="Special">,</span> sep <span class="Statement">=</span> <span class="Constant">&quot;&quot;</span><span class="Special">)</span>

<span class="Comment"># load R function def_call_stata_nordcan_rs</span>

<span class="PreProc">source</span><span class="Special">(</span><span class="Constant">&quot;def_call_stata_nordcan_rs.R&quot;</span><span class="Special">)</span>

<span class="Comment"># test using call_stata_nordcan_rs </span>
<span class="Comment"># call_stata_nordcan_rs write file &quot;call_stata_nordcan_rs.do&quot;</span>

<span class="Identifier">call_stata_nordcan_rs</span><span class="Special">(</span>
	<span class="Constant">&quot;synthetic_data.csv&quot;</span><span class="Special">,</span>
	<span class="Constant">&quot;synthetic_data_out.csv&quot;</span><span class="Special">,</span>
	<span class="Constant">&quot;stnet&quot;</span>
	<span class="Special">)</span>

dofile <span class="Statement">=</span> <span class="Constant">&quot;call_stata_nordcan_rs.do&quot;</span>

<span class="Comment"># Stata need to be forced to start in current dirctory</span>

wd <span class="Statement">=</span> <span class="Identifier">getwd</span><span class="Special">()</span>

<span class="Comment"># <a href="https://www.stata.com/support/faqs/windows/batch-mode/">https://www.stata.com/support/faqs/windows/batch-mode/</a></span>

flag <span class="Statement">=</span> <span class="Constant">&quot;/e&quot;</span>
dofile <span class="Statement">&lt;-</span> <span class="Identifier">paste</span><span class="Special">(</span> wd <span class="Special">,</span> dofile<span class="Special">,</span> sep <span class="Statement">=</span> <span class="Constant">&quot;/&quot;</span> <span class="Special">)</span>
args <span class="Statement">&lt;-</span> <span class="Identifier">paste</span><span class="Special">(</span> flag<span class="Special">,</span> dofile <span class="Special">,</span> sep <span class="Statement">=</span> <span class="Constant">&quot; &quot;</span> <span class="Special">)</span>

<span class="Identifier">system2</span><span class="Special">(</span> stata_prog<span class="Special">,</span> args <span class="Statement">=</span> args <span class="Special">)</span>

<span class="Comment">###############################################################</span>
</pre>
</body>
</html>