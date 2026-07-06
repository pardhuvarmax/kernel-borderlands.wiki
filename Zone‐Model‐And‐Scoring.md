<html><head></head><body><h1>Zone Model &amp; Behavioral Scoring Engine (BSE)</h1>
<p>Every tracked process is continuously assigned to one of three execution zones based on its smoothed <strong>Behavioral Risk Score</strong> (S&lt;sub&gt;t&lt;/sub&gt; / EMA score). A <strong>zone transition</strong> — not an individual syscall — is the fundamental unit of analysis.</p>
<h2>Dimensions</h2>
<p>The composite score is a weighted sum across six behavioral dimensions:</p>

Index | Dimension | Weight | Source
-- | -- | -- | --
0 | KB_DIM_PROCESS | 20% | fork/exec/exit lineage
1 | KB_DIM_SYSCALL | 25% | windowed syscall-distribution entropy
2 | KB_DIM_PRIVILEGE | 20% | UID/GID/capability transitions
3 | KB_DIM_FILE | 10% | sensitive file access
4 | KB_DIM_NETWORK | 10% | connect/bind activity
5 | KB_DIM_MEMORY | 15% | RWX / anon+exec mappings, W^X violations


<p>Every non-terminal containment action is designed to be reversible if the process's score normalizes.</p></body></html>