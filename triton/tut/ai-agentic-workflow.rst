==========================================
Getting started with AI assisted workflows
==========================================

.. admonition:: Abstract

  This page describes what users should know about agentic workflows
  in Triton and how to get started with them.

What are the key pieces in agentic workflows?
---------------------------------------------

For a more thorough explanation on how AI agents work, see
`AI agents unveiled <https://www.youtube.com/watch?v=8Ol1aTYCiUM>`__-talk
given by Simo Tuomisto from Aalto SciComp.

Large language models
~~~~~~~~~~~~~~~~~~~~~

Large language models predict next tokens based on the previous ones they
have been given. They are used by coding agents as the brain of their
operation.

These can be provided by multiple providers via LLM APIs. For approved
providers, see
`AI in Aalto <https://www.aalto.fi/en/services/ai-in-aalto>`__-page
for more information.

Few providers you can currently use:

- Aalto SciComp provides locally hosted open source models (GLM, Qwen) via
  `llm-gateway <https://llm-gateway.aalto.fi/>`__. Employees of Aalto University
  can create keys via the website. You need to have Aalto VPN enabled or you
  need to be in Aalto network to access this service.
- Aalto ITS provides models by OpenAI (ChatGPT) and Google (gemma) via their
  Azure APIs. See `this page <https://www.aalto.fi/en/services/aalto-ai-apis>`__
  for more information on how to request a key.

Agent
~~~~~

Agent is an AI persona that, based on user's request, uses LLMs to determine
things that it should do and that uses tools provided by a harness to accomplish
the user's request.

Harness
~~~~~~~

Harness is a program that runs agents. It starts giving agents a possibility of
doing tool calls that can affect the real world.

Typical tool calls include:

- Reading files
- Editing files
- Doing web searches
- Running arbitrary command line commands

Because harnesses run under your command line, they can do whatever you can do.
This makes it imporant to limit the possibilities of what the harnesses
can access and do. Otherwise, if the agent so chooses, they can leak information to
the LLM providers or run commands that could cause harm.

Using moat to secure your harnesses
-----------------------------------

Configuring harnesses to use LLM endpoints
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In Triton we recommend that you use `moat <https://github.com/AaltoRSE/moat>`__
to secure your harnesses.

Moat helps you to control your agents by running the agents in containers. This
means that the agent will get a different home directory than your normal home
directory and will only have access to the directories you give them access.

You are responsible for what the agent does.  Keep heavy compute off the
login node, keep secrets out of agent-readable trees, and save work often.
Full policy: :doc:`/triton/usage/ai-agents`.

.. tabs::

   .. tab:: Automatic configuration of Aalto's endpoints (recommended)

      In Triton we have provided an installation tool that automatically
      configures harnesses against Aalto provided LLM endpoints:

      .. code-block:: shell

         module load moat-agents

         moat-harness-conf

      When prompted, provide your LLM gateway key and/or Aalto Azure
      API key to the installation tool.

   .. tab:: Manual configuration of endpoints by editing configurations

      You can manually configure the endpoints by starting a terminal and
      configuring the harnesses manually. The following command starts
      an interactive terminal in the container:

      .. code-block:: shell

         module load moat-agents

         moat run -n agents bash

      After that, you can configure the harnesses by editing its configuration
      file or by using the harnesses own configuration tools.


Triton-specific skills and agentic instructions
-----------------------------------------------

Agents do not know Triton's documentation, tools, or policies by
default.  Give them these kinds of local knowledge so they look things up
instead of guessing.


MCP server
~~~~~~~~~~

An MCP (`Model Context Protocol
<https://modelcontextprotocol.io>`__) server can expose tools to your agent
harness.  On Triton, you can connect to the hosted SciComp Docs MCP.  It provides a documentation lookup tool, ``search_scicomp_docs``, which searches relevant
pages and returns excerpts with published ``https://scicomp.aalto.fi/`` URLs.

The endpoint ``https://docs.triton.aalto.fi/mcp/`` is reachable only from
inside the Triton network — in practice when your agent runs on
``code.triton.aalto.fi`` (SSH or Remote-SSH), including inside moat on that
host. 

Each harness has its own MCP settings location and syntax.  Examples for
connecting to the SciComp Docs MCP:

.. tabs::

   .. tab:: Codex

      From the shell::

         codex mcp add scicomp-docs --url https://docs.triton.aalto.fi/mcp/

      Then verify inside Codex with ``/mcp``.

   .. tab:: Cursor

      Add this to your MCP servers config (Cursor Settings → MCP)::

         {
           "mcpServers": {
             "scicomp-docs": {
               "url": "https://docs.triton.aalto.fi/mcp/"
             }
           }
         }

      Reload MCP if Cursor asks you to, then confirm ``search_scicomp_docs``
      appears in the tool list.

   .. tab:: Claude Code

      ::

         claude mcp add --transport http scicomp-docs https://docs.triton.aalto.fi/mcp/

      Verify with ``claude mcp list`` or ``/mcp``.  Use ``--scope user`` for
      all projects.  If you configure via JSON, include ``"type": "http"`` —
      a bare ``url`` entry is treated as stdio and skipped.

   .. tab:: Other (JSON)

      Many OpenAI-compatible / MCP clients accept a JSON block like this —
      place it in that client's MCP config file::

         {
           "mcpServers": {
             "scicomp-docs": {
               "url": "https://docs.triton.aalto.fi/mcp/"
             }
           }
         }

Ask a docs question in chat (for example “How do I request a GPU on
Triton?”) and check that the agent calls ``search_scicomp_docs`` and cites
the returned URLs.  In agent / auto mode it may call the same tool whenever
it needs Triton or SciComp facts.

Full client notes are in the `docs MCP guide
<https://github.com/AaltoSciComp/llm-examples/blob/main/triton-mcp/docs-mcp.md>`__.


Triton skills
~~~~~~~~~~~~~

`triton-skills <https://github.com/AaltoSciComp/triton-skills>`__ provides
agent skills for Triton-specific workflows and safety posture — not generic
Slurm or Python tutorials.  On Triton, use the shared tree
``/scratch/shareddata/triton-skills/``.

These skills are recommended for all Triton projects as a shared baseline.
They are not the only skills you can use: you may also add your own project
or harness skills. Review any skill you write or import with the
same care as third-party content (see the warning below).

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Skill
     - Use when
   * - ``triton-agent-hygiene-skill``
     - Agent etiquette, ``code.triton``, secrets, job storms
   * - ``triton-sbatch-drafting-skill``
     - Draft ``#SBATCH`` scripts (serial / array / GPU / MPI)
   * - ``triton-job-monitoring-skill``
     - ``slurm q``, ``seff``, right-sizing
   * - ``triton-modules-envs-skill``
     - Lmod, conda/mamba, central envs
   * - ``triton-llms-skill``
     - Hugging Face / LLMs, shared model cache, ``scicomp-llm-env``
   * - ``triton-storage-io-skill``
     - ``$HOME`` / ``$WRKDIR`` / project scratch, quotas, I/O
   * - ``triton-containers-skill``
     - Apptainer/Singularity, binds, GPU / ``--nv``, ARM

Install the full set by **symlinking** (do not copy) so shared-tree updates
apply automatically::

   REPO=/scratch/shareddata/triton-skills

.. tabs::

   .. tab:: Cursor

      Personal::

         mkdir -p ~/.cursor/skills
         for d in "$REPO"/triton-*-skill; do
           ln -sfn "$d" ~/.cursor/skills/"$(basename "$d")"
         done

      Project-local::

         mkdir -p .cursor/skills
         for d in "$REPO"/triton-*-skill; do
           ln -sfn "$d" .cursor/skills/"$(basename "$d")"
         done

   .. tab:: Claude Code

      ::

         mkdir -p ~/.claude/skills   # or .claude/skills in a project
         for d in "$REPO"/triton-*-skill; do
           ln -sfn "$d" ~/.claude/skills/"$(basename "$d")"
         done

   .. tab:: Codex

      ::

         mkdir -p ~/.codex/skills
         for d in "$REPO"/triton-*-skill; do
           ln -sfn "$d" ~/.codex/skills/"$(basename "$d")"
         done

.. warning::

   Skills can be a prompt-injection vector (see the risk table in
   :doc:`/triton/usage/ai-agents`).  Treat every skill as executable
   third-party content: read its instructions and scripts before adding
   it, and reject any skill that asks for credentials, weakens
   confirmation settings, or sends project data elsewhere.

Triton agent rules
~~~~~~~~~~~~~~~~~~

Agent harnesses store persistent rules under different names
(``CLAUDE.md``, ``AGENTS.md``, Cursor/Codex user rules, and so on).  Use
**global rules** for every session on Triton, and **project rules** for one
repository's modules, data paths, and job conventions.  Keep both short
enough that the agent can follow them.

The maintained Triton HPC rules lives in
(`triton-rules.md
<https://github.com/AaltoSciComp/triton-skills/blob/main/triton-rules.md>`__).
On Triton the same file is at
``/scratch/shareddata/triton-skills/triton-rules.md``.

No need to replace your ``AGENTS.md`` / ``CLAUDE.md`` with that file.  Keep
your own harness instructions, and add an additional line that points the
agent at the shared policy when it works on Triton, for example::

   When working on HPC, read
   /scratch/shareddata/triton-skills/triton-rules.md
   and follow the policies there.

Put that in ``AGENTS.md``, ``CLAUDE.md``, Cursor rules, or the equivalent
your agent loads.

.. admonition:: Current ``triton-rules.md`` (live from GitHub)
   :class: dropdown

   .. raw:: html

      <div data-triton-rules
           data-rules-url="https://raw.githubusercontent.com/AaltoSciComp/triton-skills/main/triton-rules.md">
        <p>Loading current Triton agent rules...</p>
      </div>
      <noscript>
        <p>This live copy requires JavaScript.  Read
        <a href="https://github.com/AaltoSciComp/triton-skills/blob/main/triton-rules.md">triton-rules.md on GitHub</a>
        or <code>/scratch/shareddata/triton-skills/triton-rules.md</code> on Triton.</p>
      </noscript>

.. note::

   Moat constrains the agent process, not Slurm jobs it submits.  A job
   started with ``sbatch`` or ``srun`` from inside moat runs on a compute
   node as your normal cluster identity and can read or change files
   outside the container mounts.  Always require approval before
   submitting jobs, and review the job script first.

For project rules, tell the agent which modules or containers to reuse,
where data and job outputs go (not ``$HOME``), and the usual partition /
time / memory / CPU or GPU and array layout for this repository.  Example
template (replace the placeholders)::

   * Read this project's documentation, existing job scripts, module
     setup, and environment files before creating or changing them.
   * Software stack (do not invent a new one unless the user asks):
     modules: <MODULE LIST>
     container or environment: <PATH OR NAME>
   * Data, job output, and temporary files go here (not $HOME):
     <PROJECT DATA PATH, e.g. $WRKDIR/...>
     <JOB OUTPUT PATH>
   * Job-script conventions unless the user asks to change them:
     partition: <PARTITION>
     typical time / memory / CPUs or GPUs: <VALUES>
     array layout: <HOW TASKS ARE GROUPED>
     output paths: <SLURM -o/-e OR EQUIVALENT>

Testing out your new workflow
-----------------------------

Put the pieces from the sections above together.  Use the recommended
automatic endpoint setup from *Using moat to secure your harnesses*, then
add Triton skills / rules / MCP inside the moat home, and run a short test.

#. **Connect.**  SSH to the coding-agent login node::

      ssh <username>@code.triton.aalto.fi

   See :doc:`connecting` if you are new to Triton.

#. **Configure endpoints** (once)::

      module load moat-agents
      moat-harness-conf

   When prompted, provide your LLM gateway key and/or Aalto Azure API key.
   This runs on the login node and writes harness configs into moat's shared
   home base.  Details are under *Using moat to secure your harnesses*
   above.

#. **Teach and ground inside moat.**  Open a shell in the container so
   skills, rules, and MCP land in the fake home (not your real
   ``$HOME``)::

      moat run -n agents bash

   Then, still inside that shell:

   - symlink the Triton skills (`Triton skills`_ above),
   - add the ``triton-rules.md`` pointer (`Triton agent rules`_ above),
   - enable the SciComp docs MCP (`MCP server`_ above).

   Exit the container with ``exit`` when finished.

#. **Pick a project directory**::

      mkdir -p ~/demo && cd ~/demo
      # … add or clone a small project …

#. **Quick test.**  From the project directory, start a harness inside
   moat:

   .. tabs::

      .. tab:: OpenCode

         ::

            moat run -n agents opencode

         Ask OpenCode to finish a half-written script in the current
         directory, run it, and summarize what changed.  Approve tool
         calls as prompted, then check that MCP / skills are available
         in the session.

      .. tab:: Codex

         ::

            moat run -n agents codex

         Give the same kind of small task as above, approve actions on
         request, and verify MCP with ``/mcp`` (and skills with
         ``/skills`` if available).

   Review every change before you rely on it.  The first ``moat run``
   may take a while while the container image is pulled.

   ``moat run -n agents`` (or ``moat run -n agents bash``) without a
   harness name opens a shell in the container.



See also
--------

* :doc:`AI agents on Triton </triton/usage/ai-agents>` — risks, accounts,
  YOLO policy, and sandbox expectations
* `docs MCP guide
  <https://github.com/AaltoSciComp/llm-examples/blob/main/triton-mcp/docs-mcp.md>`__
* `ASC agent configs <https://github.com/AaltoSciComp/llm-examples/tree/main/agent-configs>`__
* `moat <https://github.com/AaltoRSE/moat>`__ — container sandbox for AI tools
* `moat-harness-conf <https://github.com/AaltoRSE/moat-harness-conf>`__ — configure
  harnesses under a moat home base from one provider specification
* Triton skills on the cluster: ``/scratch/shareddata/triton-skills``
