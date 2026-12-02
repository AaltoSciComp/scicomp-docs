AI Agents on HPC
================

AI agents like `Claude Code <https://code.claude.com/docs/en/overview>`__ or
`OpenAI Codex <https://openai.com/codex/>`__ (via Command Line Interface or
`VSCode plugin <https://marketplace.visualstudio.com/search?term=ai%20code&target=VSCode&category=All%20categories&sortBy=Installs>`__)
are getting popular and some of our Triton users have started using them for coding assistance
or Slurm monitoring and job management. We want to encourage researchers to use these tools
responsibly, and to learn together how to use them well.

AI agents are powerful and can introduce security risks or disruptions for you and for other
users of the cluster. We want to develop good practices for working with AI agents on Triton,
and more broadly on any computer you use.

.. warning::

   30/10/2026: We are contacting users who are running agents on triton main login node.
   Please move your coding agents to ``code.triton.aalto.fi``. "YOLO" mode is not allowed.
   For step-by-step setup with moat, see
   :doc:`/triton/tut/ai-agentic-workflow`.



How do I run a coding agent? Am I running an agent on Triton?
--------------------------------------------------------------

It depends on your workflow. Here are some of the most common setups:

#. **VS Code (or other editor) with coding agent running only on your computer:** You run
   VS Code on your computer with
   `coding agent extensions <https://marketplace.visualstudio.com/search?term=ai%20code&target=VSCode&category=All%20categories&sortBy=Relevance>`__
   (GitHub Copilot, Cline, Claude Code, etc) without any remote SSH to Triton. Queries are
   sent to an external Large Language Model (LLM) provider and you should have an account
   there (see *Connecting agents to LLM APIs* below). Nothing runs on Triton, so this is
   fine from a cluster perspective, but you can still face many of the risks listed in the
   table below.

#. **CLI agent only on your computer:** This is similar to the scenario above, but this time
   you use a command line interface tool like Claude Code or OpenAI Codex. You are running
   the agent locally on your computer and your code and data are sent to the remote LLM
   provider. Again, nothing runs on Triton.

#. **VSCode with remote SSH to Triton:** You open VS Code on your computer, but this time you
   connect to ``code.triton.aalto.fi`` via remote SSH. In this case VS Code server runs on Triton's
   login node and any coding agent extension also runs there.

#. **CLI agents over SSH on Triton:** You SSH into ``code.triton.aalto.fi`` and from the terminal
   start a command line agent such as Claude Code or OpenAI Codex. The agent runs on the
   login node and sends your code and other data it can access to the remote LLM provider.

#. **Coding agent on a dedicated node** You request resources via ``srun`` or ``sbatch`` and run the
   agent in the allocated node.

For scenarios 3–5 on Triton, prefer running the agent inside moat.  See
:doc:`/triton/tut/ai-agentic-workflow`.

Please note that if you are connecting to ``triton.aalto.fi`` with your coding tool (VS Code,
Claude Code, Codex, PyCharm, …) please use the dedicated login node
``code.triton.aalto.fi`` instead of ``triton.aalto.fi``. From November 2026 we will contact
users who are running coding agents on the Triton main login node and ask them to move to
the dedicated node.



I am running a coding agent, what should I do?
-----------------------------------------------

If you are running a coding agent, we ask for your cooperation and we would like you to:

#. Tell us which agent you use and how you use it at the `daily zoom garage
   <https://scicomp.aalto.fi/help/garage/>`__ or in the `Zulip chat
   <https://scicomp.zulip.cs.aalto.fi/>`__.
#. Be aware of what could go wrong. We summarised some of the risks in the table below.
#. Save your work frequently. Triton admins will have to kill agent processes (or other
   processes) if they affect system stability.
#. If you (or we) suspect that something went wrong with your agent, we are happy to check
   the logs with you.
#. Finally, keep in mind that responsibility always lies with the person operating the AI
   agent; if something goes wrong, the AI itself cannot be held accountable.

We will get in touch with those of you running AI agents.


Common problems with coding agents and how to avoid them
---------------------------------------------------------

The table below summarises some of the things that could go wrong and how you could mitigate
risks.

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Category
     - What could go wrong?
     - What should I do?
   * - Software & supply chain
     - Agents may install packages automatically from public registries (PyPI, npm, CRAN,
       Conda-Forge, etc.). Some may be malicious, compromised, or part of
       `typosquatting <https://en.wikipedia.org/wiki/Typosquatting>`__ /dependency confusion
       attacks.
     - Review what gets installed during and after sessions, or, even better, take care of
       installations *before* running the agent. For your own computers: never run agents with
       elevated privileges. In general: avoid using the most recent version of packages. Read
       more at the `OWASP website <https://owasp.org/www-community/Component_Analysis>`__.
   * - Prompt injection
     - Agents read files, documentation, and web pages as part of their work. A malicious
       package README, a GitHub comment, or webpage may contain hidden instructions that
       hijack the agent's behaviour — for example, causing it to execute unexpected commands.
       This is called prompt injection and is difficult to detect.
     - Be cautious about which URLs or repositories you let the agent browse. Some agents
       also use "skills" — installable extensions written as markdown files — which can
       contain malicious instructions. Review what the agent does after it reads external
       content and check which skills your agent is using. Prefer agents that ask for
       confirmation before taking actions following a web or file lookup. See also:
       `an extensive review article on prompt injection attacks
       <https://arxiv.org/html/2601.17548v1>`__.
   * - Code & data confidentiality
     - Code, file contents, and error messages are sent to an external LLM provider's servers.
       Sensitive data, unpublished results, personal data (GDPR), or secrets (passwords, API
       keys, tokens) may be exposed. You might also expose code to other users of the shared
       HPC node (e.g. login node).
     - Never process sensitive or confidential data through an agent: instead, work with
       synthetic data. Keep secrets out of files/folders the agent can access. Running the
       agent inside a container can limit its potential *blast radius*. CLI agents like Claude
       code also typically run ``python -c <long python code here>`` which are visible to other
       users of the cluster. 
   * - LLM provider data retention
     - The LLM provider may retain your queries according to their own privacy policy
       (`up to 5 years for Claude <https://code.claude.com/docs/en/data-usage>`__,
       `30 days for OpenAI <https://developers.openai.com/api/docs/guides/your-data>`__).
     - Read and understand the privacy policy of the AI tool you are using before your first
       session. Not sure? Get in touch with us.
   * - Triton cluster stability
     - Agents may submit batch jobs, run shell commands, spawn runaway loops, or consume
       excessive CPU/memory/I/O, affecting all users on shared infrastructure (e.g. login
       node). Patterns that are fine on a laptop can cause serious problems on a cluster:
       agents aggressively monitoring running jobs via squeue/sacct queries, submitting tens
       of thousands of small jobs instead of combining them, or aggressive I/O patterns can
       all cause instabilities for other users. Agents don't know Triton's specific setup:
       always verify Slurm job parameters against the Triton documentation before submitting.
     - Monitor your agent sessions actively; ideally don't run more than one agent. Terminate
       processes that behave unexpectedly. If agents become disruptive, we may introduce
       automations to moderate their activities so that other users are not affected.
   * - Login node availability
     - If the login node becomes unstable, Triton admins will stop active agentic processes
       without prior notice before attempting a reboot. In-progress work may be lost.
     - Save your work frequently. Do not rely on long-running unsupervised agent sessions on
       the Triton login node.
   * - Autonomous file actions
     - Agents can modify, overwrite, or delete files without asking for confirmation at each
       step.
     - Use version control (git) or take backups before and during agent sessions (remember:
       scratch is not backed up). Don't delegate git commands to your agent; instead ask which
       commands to run and run them in a separate terminal. Optimally the agent does not have
       access to your git credentials (keys or password).
   * - Agent mistakes & hallucinations
     - Agents may misinterpret instructions or produce plausible-looking but incorrect commands
       or code resulting in invalid research findings.
     - Review all agent-generated changes before using them in research or production
       workflows. Publishing results that are fabricated or falsified is academic misconduct
       and can result in retraction.
   * - Copyright & plagiarism
     - AI-generated code may incorporate patterns from copyrighted training data.
       `Finnish <https://tenk.fi/sites/default/files/2026-02/Use%20of%20Artificial%20Intelligence%20in%20Research_UNOFFICIAL%20TRANSLATION_DRAFT_0.pdf>`__
       and `European research integrity guidelines <https://allea.org/code-of-conduct/>`__
       require disclosure of AI assistance in publications and grant applications.
     - Check licensing of generated code. Disclose AI assistance as required by the
       `ALLEA European Code of Conduct for Research Integrity
       <https://allea.org/code-of-conduct/>`__.
   * - Third-party terms of service and support
     - Each AI coding tool (e.g., GitHub Copilot, Cursor, Cline, Continue.dev) has its own
       terms of service. Triton admins or IT services do not provide support for these tools.
     - Read and comply with the terms of service of each tool you use. Tool-specific issues
       should be discussed with the provider of the tool.
   * - Aalto approved tools
     - There are no officially approved ways to use AI agents on Aalto systems.
     - With some agents (e.g. Codex) it is possible to use endpoints hosted in the EU Azure
       datacentre similarly to what is done with `ai.aalto.fi <http://ai.aalto.fi>`__. This
       requires some extra set-up and is currently being tested. In general these tools can
       never be 100% secure, so it is best to work only with public data, or fake synthetic
       data.
   * - Ethical and responsible AI
     - Using generative AI systems built on
       `data scraped without explicit consent from creators or copyright holders
       <https://legalblogs.wolterskluwer.com/copyright-blog/the-bartz-v-anthropic-settlement-understanding-americas-largest-copyright-settlement/>`__
       and `significantly affecting the environment <https://arxiv.org/abs/2603.20897>`__
       might not align with your ethical principles.
     - Consider using AI tools which were built responsibly. Unfortunately this is easier said
       than done: let's work on this together!


Connecting agents to LLM APIs
-----------------------------

Which services and accounts
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The coding agent itself is just a process that packages your code, questions, plans, and data
into a clever "prompt" that is sent to a remote AI system — very similar to chatting with
ChatGPT or `duck.ai <http://duck.ai>`__, but this time you do not control what is sent to the
remote large language model. The output from the LLM is then interpreted by the harness to run actual
commands in your computer. Remote LLMs for coding agents often require a registration and in most cases you need
to buy the service from the provider (e.g. OpenAI for Codex or Anthropic for Claude Code).
GitHub Copilot allows some free credits for GitHub accounts that are
`registered as a teacher <https://docs.github.com/en/education/about-github-education/github-education-for-teachers/apply-to-github-education-as-a-teacher>`__
(in practice this is suitable for any Aalto researcher or academic staff, since they are all
teaching assistants or supervisors/mentors of other students or researchers). There are also
Aalto-hosted options: the `local LLM gateway </aalto/llm-web-apis/>`__ and the
`Aalto AI APIs <https://www.aalto.fi/en/services/aalto-ai-apis>`__.
The latter service (by ITS) gives access both to local models and external service providers that have contracts in place with Aalto for model usage.


Configuring a custom or OpenAI-compatible API
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Some agent harnesses can use a custom or OpenAI-compatible API instead of the
vendor's default service.  The exact setting names differ between agents, but
the setup usually requires:

* the API provider or protocol (often ``openai`` or ``openai-compatible``);
* the API base URL;
* a model or Azure deployment name; and
* an API key or other authentication token.

To configure one:

#. Request access to the service and obtain its current base URL, available
   model names, and authentication instructions.
#. Follow your agent's documentation for a custom provider or base URL.
   Azure OpenAI may additionally require a deployment name and API version.
#. Put credentials in environment variables or the agent's secret store, not
   in a repository, rule, skill, prompt, shell history, or command-line
   argument.  Restrict permissions on any file containing a credential.
#. Start with a small test.

On Triton, the recommended path is ``moat-install`` (see
:doc:`/triton/tut/ai-agentic-workflow`).  For manual examples connecting
coding agents to the `Aalto Azure OpenAI API
<https://www.aalto.fi/en/services/aalto-ai-apis>`__ and the `Aalto LLM
Gateway </aalto/llm-web-apis/>`__, see the `ASC agent configs
<https://github.com/AaltoSciComp/llm-examples/tree/main/agent-configs>`__.

If you are uncertain which service fits your use case or have problems
configuring the agent, contact the :ref:`daily garage help session <garage>`.


Policy notes for Triton
-----------------------

.. warning::

   **Why is full auto-approval mode (aka YOLO) not allowed on Triton?**

   "YOLO" mode (automatic execution without *any* human approval) removes an
   important safety checkpoint: the human in the loop. This is sometimes run as
   the "dangerously-skip-permissions" option in coding agents. On a shared HPC
   cluster, even an unintended action can affect other users or the entire
   system.

   For example, an agent might access other users' accidentally writable
   directories, overload the Slurm controller with frequent queries, or submit
   thousands of jobs without supervision.

   **Selecting a working directory or specifying some "skills" in the system
   prompt is not necessarily a security boundary.** Agents generally inherit
   your filesystem permissions, and instructions and skills alone cannot
   guarantee safe behaviour.

   While sandboxing and containers can mitigate some risks, these protections
   must be technically enforced and correctly configured by each user. We
   cannot rely solely on individual users to configure and continuously
   supervise unrestricted agents.

   **For these reasons, YOLO mode is not permitted on Triton.**

Agents and their commands usually inherit your file permissions. Selecting a
project directory does not by itself keep the agent out of ``$HOME`` (API keys,
SSH config, and other secrets). Prefer approval for commands and file changes.

On Triton, moat is the highly recommended way to isolate coding agents: it
runs them in a container that exposes only the directories you choose. See
:doc:`/triton/tut/ai-agentic-workflow` for setup. Moat only sandboxes the
agent process itself: Slurm jobs submitted from inside moat (``sbatch``,
``srun``, and similar) run on compute nodes under your normal cluster
identity and are **not** limited to the container's mounts, so a job script
can still reach or change files outside that sandbox. Require approval
before submitting jobs, and review scripts as carefully as any other
cluster command. Even with moat, anything the agent can read may still be
sent to an external model provider, so keep API keys in environment
variables or the agent's secret store — not in a repository, rule, skill,
prompt, shell history, or command-line argument — and restrict permissions
on any file that contains a credential. Also, the data-handling
requirements above still apply.


Getting started
---------------

For the recommended Triton setup with ``moat`` / ``moat-install``, Triton
skills and rules, see the SciComp docs MCP (``search_scicomp_docs``), and do a quick
test, see :doc:`/triton/tut/ai-agentic-workflow`.

Further references:

* `ASC agent configs <https://github.com/AaltoSciComp/llm-examples/tree/main/agent-configs>`__ —
  connecting coding agents to Aalto Azure OpenAI and the LLM Gateway
* `docs MCP guide
  <https://github.com/AaltoSciComp/llm-examples/blob/main/triton-mcp/docs-mcp.md>`__
* `triton-skills <https://github.com/AaltoSciComp/triton-skills>`__ /
  ``/scratch/shareddata/triton-skills/`` on Triton

Ask at the :ref:`daily garage help session <garage>` for further help.
