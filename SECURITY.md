# Security

`kiln dev` is a development server. It is not built or tested for production
traffic, so do not put it on the open internet.

That said, an action's allow rules and argument checks are meant to hold
whatever a request sends. If you find a way past a guard or an allow rule,
around an enum check, or into another user's data, please report it privately
through [GitHub's security advisories](https://github.com/chrisnordrum/kiln/security/advisories/new)
rather than in a public issue. Only the latest release is supported.
