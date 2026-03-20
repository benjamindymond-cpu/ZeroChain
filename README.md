# ZeroChain

Minimal truth-seeking chain from zero.

~240 lines of Python. No LLM. No server. Starts empty.  
Only hard rules: provenance (hashed + linked + immutable) and revision (challenge, fork, reconcile, prune anything).

Everything else (axioms, anchors, gravity, meaning) is proposed, challenged, reconciled or neglected into existence.

Friction (attention cost, neglect) is the selector — not code, not god.

### Quick start

	At > prompt:
		show — see chain
		add <text> — add to tip
		add-from <hash> <text> — fork from any node
		challenge <hash> <reason> — critique any node
		reconcile <hash> <summary> [target] — collapse branch to core
		branches <hash> — view subtree
		quit — exit

Philosophy:
	Branching creates friction instantly.
	Low-value branches wither through neglect (emergent gravity).
	Reason reduces friction only when anchored to external reality.
	Duality survives as the non-dodge resolution.
	The only friction-independent level is the unobserved genesis.

Fork it. Break it. See what survives.

MIT License - do whatever you want. 

```bash
git clone https://github.com/benjamindymond-cpu/ZeroChain.git
cd ZeroChain
python ZeroChain.py