<html><head></head><body><h3>Documentation for <code inline="">fs_log</code></h3>
<h4>Overview</h4>
<p>The <code inline="">fs_log</code> function is a versatile logging mechanism for shell scripts, designed to log detailed information about errors and events in a consistent and structured manner. It captures essential metadata such as timestamps, process IDs, user details, and error messages. The function also supports context-aware logging, allowing logs to be directed to specific files based on the calling context. By integrating with other FunShell components like <code inline="">fa_dsourc</code> and <code inline="">fa_rules</code>, it offers comprehensive error management and logging functionality.</p>
<hr>
<h3><strong>Usage</strong></h3>
<pre><code class="language-bash">fs_log &lt;parameters&gt;
</code></pre>
<h4>Parameters:</h4>
<p>The function accepts a variety of parameters that dictate how the error or event should be logged. Key parameters include:</p>
<ul>
<li><code inline="">--last</code>: The last argument passed to the command (optional).</li>
<li><code inline="">--error</code>: The error code to log (e.g., <code inline="">$?</code> from the last command).</li>
<li><code inline="">--cmd</code>: The command that was executed.</li>
<li><code inline="">--code</code>: A custom error code (optional).</li>
<li><code inline="">--msg</code>: The error or message to log (default is "No Details").</li>
</ul>
<hr>
<h3><strong>Logging Details</strong></h3>
<p>The <code inline="">fs_log</code> function logs various aspects of an error or event, including the following:</p>
<ol>
<li>
<p><strong>Timestamp</strong> (<code inline="">time</code>):</p>
<ul>
<li>Logs the current date and time in the format <code inline="">YYYY-MM-DD;HH:MM:SS</code>.</li>
</ul>
</li>
<li>
<p><strong>User</strong> (<code inline="">user</code>):</p>
<ul>
<li>Logs the user executing the script.</li>
</ul>
</li>
<li>
<p><strong>Process ID</strong> (<code inline="">proc</code>):</p>
<ul>
<li>Logs the process ID of the current shell.</li>
</ul>
</li>
<li>
<p><strong>Error Code</strong> (<code inline="">error</code>):</p>
<ul>
<li>Captures the exit code of the last executed command.</li>
</ul>
</li>
<li>
<p><strong>Message</strong> (<code inline="">msg</code>):</p>
<ul>
<li>The message describing the error or event. If not provided, defaults to <code inline="">"No Details"</code>.</li>
</ul>
</li>
<li>
<p><strong>File and Path</strong> (<code inline="">file</code> and <code inline="">path</code>):</p>
<ul>
<li>Logs the log file name and path. The log file is created in the specified directory, and the function attempts to create the file if it doesn't exist.</li>
</ul>
</li>
<li>
<p><strong>Line Number</strong> (<code inline="">line</code>):</p>
<ul>
<li>Captures the line number where the error occurred.</li>
</ul>
</li>
<li>
<p><strong>Log Context</strong> (<code inline="">ctxt</code>):</p>
<ul>
<li>Uses the context of the calling function (<code inline="">FUNCNAME[1]</code>) to determine the appropriate logging context.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Core Features</strong></h3>
<ol>
<li>
<p><strong>Context-Aware Logging</strong></p>
<ul>
<li>The function automatically adapts based on the context of the calling function. This allows logs to be written to different files or follow different logging rules depending on the situation.</li>
</ul>
</li>
<li>
<p><strong>Error Logging</strong></p>
<ul>
<li>Logs detailed error information, including the error code, line number, and the command executed, enabling full traceability of issues.</li>
</ul>
</li>
<li>
<p><strong>Log File Management</strong></p>
<ul>
<li>Automatically creates the log file if it doesn't exist, and attempts to create a new file if the current file is not writable. It handles file naming by appending increment numbers when needed.</li>
</ul>
</li>
<li>
<p><strong>Severity and Message Formatting</strong></p>
<ul>
<li>Allows the definition of error severity (<code inline="">grau</code>), with the option to format the message in different ways using custom patterns.</li>
</ul>
</li>
<li>
<p><strong>Customizable Logging</strong></p>
<ul>
<li>Supports customizable log messages, with the ability to specify the format or log content using patterns defined in the configuration (<code inline="">vl_log[patt]</code>).</li>
</ul>
</li>
<li>
<p><strong>Multiple Output Targets</strong></p>
<ul>
<li>Logs messages to multiple targets, such as standard error (<code inline="">stderr</code>) or custom output locations defined by <code inline="">media</code> settings.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Metadata Structure</strong></h3>
<p>The <code inline="">fs_log</code> function uses an associative array to store metadata about the log entry. The keys and their meanings are as follows:</p>

Key | Description
-- | --
last | The last argument passed to the command.
all | All arguments passed to the command.
error | The error code returned by the command.
line | The line number where the error occurred.
orig | The name of the script where the error originated.
code | The custom error code (optional).
msg | The message associated with the error.
proc | The process ID of the current shell.
time | The timestamp when the log was created.
user | The user executing the script.
grau | The severity level of the log (e.g., dg, bg).
media | Defines the output targets for the log message (e.g., term, file).
out | Specifies where to send the log message (e.g., stderr, exit).
ctxt | The context of the log (e.g., function name).
file | The log file name.
host | The hostname where the script is executed.
path | The path to the log directory.
rule | The rule applied to the log message (optional).
imax | The maximum retry attempts for file writing.
term | The terminal output for logging.


<hr>
<h3><strong>Internal Functions</strong></h3>
<ol>
<li>
<p><strong><code inline="">fa_ppar</code></strong></p>
<ul>
<li>Parses and normalizes parameters into the <code inline="">log</code> associative array.</li>
</ul>
</li>
<li>
<p><strong><code inline="">fa_rules</code></strong></p>
<ul>
<li>Uses predefined rules to modify the behavior of logging, such as determining the severity or action to take.</li>
</ul>
</li>
<li>
<p><strong><code inline="">fa_parse</code></strong></p>
<ul>
<li>Parses and applies custom patterns to the log message (<code inline="">vl_msg</code>).</li>
</ul>
</li>
<li>
<p><strong><code inline="">fs_log</code></strong></p>
<ul>
<li>The main logging function, which handles the creation of the log entry, manages the file creation, and writes the log message.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Examples</strong></h3>
<h4>Logging an Error to a File:</h4>
<pre><code class="language-bash">fs_log --error 1 --msg "Critical file not found" --cmd "cp /source /destination"
</code></pre>
<h4>Logging a Warning with Custom Severity:</h4>
<pre><code class="language-bash">fs_log --error 2 --msg "Low disk space warning" --grau "bg"
</code></pre>
<h4>Deferring Error Handling:</h4>
<pre><code class="language-bash">fs_log --error 100 --msg "Non-critical issue, deferring" --out "exit"
</code></pre>
<hr>
<h3><strong>Notes</strong></h3>
<ol>
<li><strong>File Creation</strong>: The log file is created in the directory specified by <code inline="">log[path]</code>. If the file already exists and is not writable, the function attempts to increment the filename (e.g., <code inline="">log_1.log</code>).</li>
<li><strong>Custom Actions</strong>: The function allows users to define custom actions for logging, such as sending the log to a remote server or taking specific actions based on the error severity.</li>
<li><strong>Default Logging</strong>: By default, logs are written to <code inline="">stderr</code>, but custom output locations can be specified using the <code inline="">media</code> and <code inline="">out</code> parameters.</li>
</ol>
<p>This function provides a powerful, flexible logging system suitable for shell scripts requiring detailed error tracking and robust management of logs in various contexts.</p></body></html>