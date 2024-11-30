<html><head></head><body><h3>Documentation for <code inline="">fs_err</code></h3>
<h4>Overview</h4>
<p>The <code inline="">fs_err</code> function provides a comprehensive error-handling mechanism for shell scripts, with capabilities such as error logging, rule-based decision making, and deferred or immediate action execution. It is designed to integrate with other FunShell components, including logging (<code inline="">fs_log</code>) and error rules management.</p>
<hr>
<h3><strong>Usage</strong></h3>
<pre><code class="language-bash">fs_err &lt;parameters&gt;
</code></pre>
<h4>Parameters:</h4>
<p>The function accepts various parameters to define error context, actions, and handling details. These parameters are processed by <code inline="">fa_ppar</code> and mapped to the <code inline="">err</code> associative array.</p>
<hr>
<h3><strong>Error Context</strong></h3>
<p>The <code inline="">fs_err</code> function dynamically adapts its behavior based on the context of the calling function. It uses <code inline="">vs_conf</code> for configurations and allows for context-specific overrides. Key configuration keys include:</p>
<ul>
<li><code inline="">vs_conf[err]</code>: Defines error handling specifics for the current context.</li>
<li><code inline="">vs_conf[log]</code>: Specifies the logging mechanism, defaulting to <code inline="">fs_log</code>.</li>
</ul>
<hr>
<h3><strong>Core Features</strong></h3>
<ol>
<li>
<p><strong>Dynamic Configuration</strong></p>
<ul>
<li>References configurations (<code inline="">vs_conf</code>) for error handling and logging.</li>
<li>Supports context-specific adjustments using <code inline="">FUNCNAME</code>.</li>
</ul>
</li>
<li>
<p><strong>Error Rules</strong></p>
<ul>
<li>Uses <code inline="">fa_rules</code> to determine the most relevant error-handling rule based on predefined configurations.</li>
<li>Rules include:
<ul>
<li><code inline="">ignore</code>: Ignores the error.</li>
<li><code inline="">halt</code>: Exits the program with the specified error code.</li>
<li>Custom actions based on user-defined functions.</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Logging</strong></p>
<ul>
<li>Logs errors with detailed metadata, including:
<ul>
<li>Timestamp</li>
<li>Line number</li>
<li>User</li>
<li>Error message</li>
<li>Error code</li>
</ul>
</li>
<li>Supports a custom logging handler (<code inline="">fs_log</code> by default).</li>
</ul>
</li>
<li>
<p><strong>Action Execution</strong></p>
<ul>
<li>Handles errors based on <code inline="">act</code> (action) configurations:
<ul>
<li><code inline="">fl_ignore</code>: Ignores the error.</li>
<li><code inline="">fl_exit</code>: Exits with a critical error message.</li>
<li>Custom actions based on user-defined functions.</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Deferred Execution</strong></p>
<ul>
<li>Allows errors to be deferred for later handling (<code inline="">defer</code> mode).</li>
<li>Provides options for background execution (<code inline="">bg</code> mode).</li>
</ul>
</li>
<li>
<p><strong>Retry Mechanism</strong></p>
<ul>
<li>Supports retries with delays (<code inline="">delay</code>) and limits on attempts (<code inline="">att</code>).</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Error Metadata</strong></h3>
<p>The <code inline="">err</code> associative array contains detailed information about the error and its context:</p>

Key | Description
-- | --
time | Timestamp of the error.
path | Current working directory.
line | Line number where the error occurred.
pid | Process ID of the current shell.
ppid | Parent process ID.
user | User executing the script.
orig | Originating file of the error.
code | Error code (customizable).
msg | Error message.
act | Action to handle the error.
grd | Error grade (dg, bg, etc.).


<hr>
<h3><strong>Internal Functions</strong></h3>
<ol>
<li>
<p><strong><code inline="">fl_exec</code></strong></p>
<ul>
<li>Determines and executes the appropriate action for the error.</li>
<li>Validates that the action is registered and supported.</li>
</ul>
</li>
<li>
<p><strong><code inline="">fl_ignore</code></strong></p>
<ul>
<li>Logs and ignores the error.</li>
</ul>
</li>
<li>
<p><strong><code inline="">fl_exit</code></strong></p>
<ul>
<li>Logs and exits the program due to a critical error.</li>
</ul>
</li>
<li>
<p><strong><code inline="">fa_ppar</code></strong></p>
<ul>
<li>Parses and normalizes parameters into the <code inline="">err</code> associative array.</li>
</ul>
</li>
<li>
<p><strong><code inline="">fa_rules</code></strong></p>
<ul>
<li>Determines the most relevant rule for handling the error.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Integration with FunShell</strong></h3>
<ul>
<li>
<p><strong>Dependencies</strong>:</p>
<ul>
<li><code inline="">fa_dsourc.sh</code>: Sources additional utility scripts.</li>
<li><code inline="">fa_ppar</code>, <code inline="">fa_rules</code>, <code inline="">fa_range</code>: Auxiliary functions for parsing, rule evaluation, and range processing.</li>
</ul>
</li>
<li>
<p><strong>Interaction</strong>:</p>
<ul>
<li><code inline="">vs_conf</code>: Central configuration store for all FunShell functions.</li>
<li><code inline="">fs_log</code>: Default logging handler.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Examples</strong></h3>
<h4>Logging a Critical Error:</h4>
<pre><code class="language-bash">fs_err act=halt code=123 msg="Critical database failure"
</code></pre>
<h4>Ignoring an Error:</h4>
<pre><code class="language-bash">fs_err act=ignore code=200 msg="Minor warning"
</code></pre>
<h4>Deferring an Error for Later:</h4>
<pre><code class="language-bash">fs_err grd=dg act=custom code=404 msg="Missing configuration file"
</code></pre>
<hr>
<h3><strong>Notes</strong></h3>
<ol>
<li>Ensure <code inline="">vs_conf</code> is properly configured for your scripts to fully utilize <code inline="">fs_err</code>.</li>
<li>Custom actions must be registered as valid shell functions before they can be used.</li>
</ol>
<p>This function serves as a robust error-handling framework for shell scripts, offering flexibility, customizability, and powerful integration options.</p></body></html>