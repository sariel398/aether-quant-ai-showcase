# Security Overview

- **Local-Only Boundary:** Backend binds to `127.0.0.1` (`TrustedHostMiddleware`) behind a strict Next.js route-allowlist proxy (`/api/v1/[...path]`) with Origin/Host checks.
- **User Isolation:** Every portfolio, watchlist, alert, and conversation query enforces `owner = request.state.owner`.
- **No Secrets or Personal Data in Public Showcase:** All personal SQLite/DuckDB databases, `.env` files, voice samples, and private training sets remain strictly local and excluded from public Git history.
