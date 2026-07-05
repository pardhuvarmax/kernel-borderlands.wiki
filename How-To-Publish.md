<html><head></head><body><h1>How to publish this as your GitHub Wiki</h1>
<p>GitHub Wikis are just a separate git repository: <code>https://github.com/&lt;owner&gt;/&lt;repo&gt;.wiki.git</code>. Every file here maps 1:1 to a wiki page (filename minus <code>.md</code> = page title, dashes render as spaces).</p>
<h2>Option A — push via git (recommended)</h2>
<ol>
<li>In your repo on GitHub, open the <strong>Wiki</strong> tab once and click "Create the first page" (this initializes the <code>.wiki.git</code> repo — required before you can push to it).</li>
<li>Clone the wiki repo locally:
<pre><code class="language-bash">git clone https://github.com/&lt;owner&gt;/kernel-borderlands.wiki.git
</code></pre></li>
<li>Copy every <code>.md</code> file from this folder into that clone (overwrite the placeholder <code>Home.md</code>):
<pre><code class="language-bash">cp /path/to/this/wiki/*.md kernel-borderlands.wiki/
</code></pre></li>
<li>Commit and push:
<pre><code class="language-bash">cd kernel-borderlands.wikigit add .git commit -m "Import full project wiki"git push
</code></pre></li>
</ol>
<h2>Option B — paste manually</h2>
<p>For each file, create a new wiki page in the GitHub UI with the same title (spaces instead of dashes, e.g. <code>Zone-Model-And-Scoring.md</code> → page title <code>Zone Model And Scoring</code>) and paste the contents.</p>
<h2>Files in this set</h2>

File | Page
-- | --
Home.md | Home (landing page)
_Sidebar.md | Custom sidebar nav (GitHub renders this automatically if present)
Architecture.md | Architecture
Zone-Model-And-Scoring.md | Zone Model And Scoring
Wire-Protocol.md | Wire Protocol
Event-Contract.md | Event Contract
Kernel-Hook-Points.md | Kernel Hook Points
Cross-Kernel-Portability.md | Cross Kernel Portability
Getting-Started.md | Getting Started
kb-core.md | kb-core
kb-control-plane.md | kb-control-plane
kb-aads.md | kb-aads
kb-dashboard.md | kb-dashboard
kb-tui.md | kb-tui
kb-checker.md | kb-checker
Team.md | Team
Contributing.md | Contributing
FAQ.md | FAQ


<p>All internal cross-links use <code>[[Double Bracket]]</code> wiki-link syntax, which GitHub resolves automatically to the matching page — no changes needed after import.</p>
<h2>Keeping it in sync</h2>
<p>Since these pages summarize content that also lives in <code>docs/</code>, <code>README.md</code>, and per-subsystem <code>README.md</code>/<code>readme.md</code> files, treat the wiki as documentation that should be updated alongside any change to:</p>
<ul>
<li>the wire protocol (<code>kb-core/userspace/bridge/</code>, <code>kb-control-plane/internal/ipc/</code>)</li>
<li>the event contract (<code>docs/architecture/kbd-contracts.md</code>)</li>
<li>scoring weights/thresholds (<code>kb-core/include/kb_scoring.h</code>, <code>config/policy.yaml</code>)</li>
<li>subsystem ownership (<code>docs/project/kb-team.md</code>)</li>
</ul></body></html>