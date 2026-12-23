<div align="center">

<!-- Dot-matrix portrait. Regenerate:
       rembg i assets/profile.jpg assets/profile-cutout.png
       python scripts/dotify.py assets/profile-cutout.png -o assets/portrait --cols 110 --equalize --detail 0.6 --color --reveal -->
<img src="assets/portrait-hd.svg" width="300" alt="Srivatsa Kamballa">

### Srivatsa Kamballa

AI engineer. I build AI agents, and the evals that prove they work.

[skamballa.dev](https://www.skamballa.dev/?r=github) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/srivatsa-kamballa) &nbsp;·&nbsp; [Email](mailto:srivatsakamballa02@gmail.com) &nbsp;·&nbsp; Chicago

</div>

<br>

Most agent demos work once. My work is finding out whether they work every time, which means real models, a few hundred runs, and numbers with confidence intervals instead of a screenshot.

Lately that's been [smcp-gateway](https://github.com/Srivatsa03/smcp-gateway), which checks every tool call an agent makes, and [rag-redteam](https://github.com/Srivatsa03/rag-redteam), an eval tool for RAG pipelines that runs in CI. Before that I built document retrieval for CCC Intelligent Solutions, and worked on fuzzing research at UIC that became a first-author paper at ICSE 2027.

I also fix bugs in the libraries most AI apps run on.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)"  srcset="assets/strip-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/strip-light.svg">
  <img src="assets/strip-dark.svg" width="100%" alt="10 merged PRs in LiteLLM, LlamaIndex, Pydantic and Haystack. First-author ICSE 2027 paper. 405 real-model agent runs behind smcp-gateway.">
</picture>

### Selected work

<!-- Cards are drawn by scripts/cards.py from assets/projects.json and refreshed weekly. -->
<table>
<tr>
<td>
  <a href="https://github.com/Srivatsa03/smcp-gateway">
    <picture>
      <source media="(prefers-color-scheme: dark)"  srcset="assets/card-smcp-gateway-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/card-smcp-gateway-light.svg">
      <img src="assets/card-smcp-gateway-dark.svg" width="420" alt="smcp-gateway">
    </picture>
  </a>
</td>
<td>
  <a href="https://github.com/Srivatsa03/rag-redteam">
    <picture>
      <source media="(prefers-color-scheme: dark)"  srcset="assets/card-rag-redteam-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/card-rag-redteam-light.svg">
      <img src="assets/card-rag-redteam-dark.svg" width="420" alt="rag-redteam">
    </picture>
  </a>
</td>
</tr>
<tr>
<td>
  <a href="https://github.com/Srivatsa03/kubemend">
    <picture>
      <source media="(prefers-color-scheme: dark)"  srcset="assets/card-kubemend-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/card-kubemend-light.svg">
      <img src="assets/card-kubemend-dark.svg" width="420" alt="kubemend">
    </picture>
  </a>
</td>
<td>
  <a href="https://github.com/Srivatsa03/psbayes-artifact">
    <picture>
      <source media="(prefers-color-scheme: dark)"  srcset="assets/card-psbayes-artifact-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/card-psbayes-artifact-light.svg">
      <img src="assets/card-psbayes-artifact-dark.svg" width="420" alt="PSBayes (ICSE 2027)">
    </picture>
  </a>
</td>
</tr>
<tr>
<td>
  <a href="https://github.com/Srivatsa03/ECI-Pipeline">
    <picture>
      <source media="(prefers-color-scheme: dark)"  srcset="assets/card-ECI-Pipeline-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/card-ECI-Pipeline-light.svg">
      <img src="assets/card-ECI-Pipeline-dark.svg" width="420" alt="ECI-Pipeline">
    </picture>
  </a>
</td>
<td>
  <a href="https://github.com/Srivatsa03/Chain-of-Thought-on-CLEVR">
    <picture>
      <source media="(prefers-color-scheme: dark)"  srcset="assets/card-Chain-of-Thought-on-CLEVR-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/card-Chain-of-Thought-on-CLEVR-light.svg">
      <img src="assets/card-Chain-of-Thought-on-CLEVR-dark.svg" width="420" alt="Chain-of-Thought-on-CLEVR">
    </picture>
  </a>
</td>
</tr>
</table>

Write-ups with the full results are on [skamballa.dev/projects](https://www.skamballa.dev/projects?r=github).

### Open source

Those forks of LiteLLM, LlamaIndex, Pydantic and Haystack are where the fixes were made. 10 merged so far.

| Project | What I changed | PR |
|---|---|---|
| LiteLLM | Added off-peak pricing, so models can charge less at certain hours. A core maintainer built on my branch and merged it. | [#31725](https://github.com/BerriAI/litellm/pull/31725) |
| LiteLLM | Fixed requests being billed twice when they used both cached and image tokens. | [#37407](https://github.com/BerriAI/litellm/pull/37407) |
| LiteLLM | Fixed one Amazon model being priced 10x too high in everyone's cost reports. | [#29693](https://github.com/BerriAI/litellm/pull/29693) |
| LiteLLM | Stopped secrets of 8 characters or fewer from showing up in plain text in logs. | [#30764](https://github.com/BerriAI/litellm/pull/30764) |
| LlamaIndex | Fixed upserts silently dropping every chunk of a document except the last. | [#22133](https://github.com/run-llama/llama_index/pull/22133) |
| LlamaIndex | Fixed search crashing on documents with no metadata. | [#22773](https://github.com/run-llama/llama_index/pull/22773) |
| Pydantic | Fixed a `json_schema_extra` setting being dropped when a callable followed it. Approved by a core maintainer. | [#13374](https://github.com/pydantic/pydantic/pull/13374) |
| Haystack | Removed false error logs on empty inputs, and wrote the OpenSearch and Elasticsearch SQL retriever docs. | [#11670](https://github.com/deepset-ai/haystack/pull/11670) [#11543](https://github.com/deepset-ai/haystack/pull/11543) [#11494](https://github.com/deepset-ai/haystack/pull/11494) |

In review: per-team token budgets for the LiteLLM proxy ([#45970](https://github.com/BerriAI/litellm/pull/45970)), a cost-routing fix in LiteLLM ([#38164](https://github.com/BerriAI/litellm/pull/38164)), and a DSPy parser fix ([#9942](https://github.com/stanfordnlp/dspy/pull/9942)).

### Background

- MS in Computer Science, University of Illinois Chicago
- Kamballa, S., et al. *A Bayesian Approach to Estimating Residual Risk of Fuzzing.* ICSE 2027, to appear.
- AWS Certified Solutions Architect
- Co-inventor on a granted Indian patent for an automated library check-in system (2023)

**Usually working in** Python, TypeScript, FastAPI, LangGraph, LlamaIndex, PyTorch, Docker, Kubernetes, AWS
