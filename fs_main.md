<html><head></head><body><h3><strong>Documentation for <code inline="">fs_main</code></strong></h3>
<p>The <code inline="">fs_main</code> function serves as the core execution module of the <strong>funshell</strong> framework. It processes command-line arguments, validates configurations, and orchestrates the execution of related functions and options. Below is a detailed breakdown of its purpose, logic, and customizable features.</p>
<hr>
<h3><strong>Purpose</strong></h3>
<p><code inline="">fs_main</code> is designed to:</p>
<ol>
<li>Ensure the necessary configurations for a script are initialized.</li>
<li>Process and validate command-line arguments dynamically.</li>
<li>Handle both short and long options, including grouped short options.</li>
<li>Provide a seamless entry point for executing modular functions and error handling.</li>
</ol>
<hr>
<h3><strong>Function Signature</strong></h3>
<pre><code class="language-bash">function fs_main {
    # Function body
}
</code></pre>
<hr>
<h3><strong>Core Features</strong></h3>
<h4>1. <strong>Configuration Initialization</strong></h4>
<ul>
<li>If the global associative array <code inline="">vs_conf</code> is not initialized, it is declared automatically.</li>
<li>Option handling is referenced dynamically through <code inline="">vs_conf</code> entries.</li>
</ul>
<h4>2. <strong>Dynamic Variable Mapping</strong></h4>
<p><code inline="">fs_main</code> uses indirection to reference configuration variables, enabling flexible modular behavior:</p>
<ul>
<li><strong><code inline="">vl_opt</code></strong>: Maps to the options configuration (<code inline="">vs_opt</code>) or a custom configuration defined by the caller.</li>
<li><strong><code inline="">vl_err</code></strong>: Maps to error-handling functions or defaults to a no-op (<code inline="">:</code>).</li>
<li><strong><code inline="">vl_shorts</code></strong>: Determines if short options are enabled.</li>
</ul>
<h4>3. <strong>Short Option Grouping</strong></h4>
<ul>
<li>Allows handling of compact, grouped short options (e.g., <code inline="">-abc</code>) by expanding them into individual options (<code inline="">-a -b -c</code>).</li>
<li>Handles short options with required arguments, ensuring proper parsing.</li>
</ul>
<h4>4. <strong>Error Handling</strong></h4>
<ul>
<li>If a custom error handler (<code inline="">vs_err[handle]</code>) is defined, it is used for consistent error reporting.</li>
</ul>
<h4>5. <strong>Execution Flow</strong></h4>
<ul>
<li>Sequentially processes arguments (<code inline="">$@</code>), matching them to the defined options (<code inline="">vs_opt</code>).</li>
<li>Executes the corresponding functions or reports an error if an option is invalid.</li>
<li>Includes fallback logic for unrecognized options, default behavior, or startup commands.</li>
</ul>
<hr>
<h3><strong>Key Variables</strong></h3>

Variable | Purpose
-- | --
vs_conf | Stores global configuration settings for the script.
vs_opt | Defines available options and their associated functions.
vs_err | Contains error-handling settings and functions.
vl_opt | References the options configuration dynamically.
vl_shorts | Controls the behavior of short options.
vl_arg_indicator | Character indicating an argument (default is =).


<hr>
<h3><strong>Option Processing</strong></h3>
<h4>Example <code inline="">vs_opt</code> Configuration:</h4>
<pre><code class="language-bash">declare -A vs_opt=(
    [default]='help 1'
    [start]='run $@'
    [--help|h]='msg help'
    [--version|v]='msg version'
    [-e]='example_function'
    [--end]='end 0'
)
</code></pre>
<ol>
<li>
<p><strong>Long Options</strong>:<br>
Matches directly, e.g., <code inline="">--help</code> calls <code inline="">msg help</code>.</p>
</li>
<li>
<p><strong>Short Options</strong>:<br>
Matches based on the <code inline="">vs_opt</code> mapping, e.g., <code inline="">-v</code> calls <code inline="">msg version</code>.</p>
</li>
<li>
<p><strong>Grouped Short Options</strong>:<br>
Expands groups like <code inline="">-abc</code> into individual options (<code inline="">-a -b -c</code>) and processes them sequentially.</p>
</li>
<li>
<p><strong>Default Behavior</strong>:<br>
Executes the <code inline="">default</code> action if an unmatched option is passed.</p>
</li>
</ol>
<hr>
<h3><strong>Error Handling</strong></h3>
<ul>
<li>The error handler (<code inline="">vs_err[handle]</code>) is invoked on invalid options or missing arguments.</li>
<li>Default errors are reported using predefined messages in <code inline="">vs_err</code>.</li>
</ul>
<hr>
<h3><strong>Customizing <code inline="">fs_main</code></strong></h3>
<p>Developers can customize <code inline="">fs_main</code> by modifying the <code inline="">vs_opt</code> array or overriding default behaviors through the <code inline="">vs_conf</code> associative array.</p>
<h4>Example Customization:</h4>
<pre><code class="language-bash">vs_conf[my_script:opt]=custom_opt
declare -A custom_opt=(
    [--custom]='custom_function'
    [--help]='msg help'
)
fs_main "$@"
</code></pre>
<hr>
<h3><strong>Example Usage</strong></h3>
<h4>Default Execution:</h4>
<pre><code class="language-bash">./script.sh --help
</code></pre>
<h4>Grouped Short Options:</h4>
<pre><code class="language-bash">./script.sh -abc
</code></pre>
<h4>Custom Startup Function:</h4>
<pre><code class="language-bash">declare -A vs_opt=(
    [start]='initialize_environment'
)
fs_main "$@"
</code></pre>
<hr>
<h3><strong>Integration with Other Modules</strong></h3>
<p><code inline="">fs_main</code> works seamlessly with other <strong>funshell</strong> modules like <code inline="">fs_err</code>, <code inline="">fs_log</code>, and <code inline="">fs_integrit</code>, making it a powerful entry point for modular script execution.</p>
<p><strong>Take a fun, make its shell—get funshell.</strong></p></body></html>