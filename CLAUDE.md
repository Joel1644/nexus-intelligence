# Nexus Intelligence — Project Config

## Stack
- Static site: HTML/CSS/JS (index.html)
- Hosting: Vercel
- Version control: GitHub

## Deploy Commands
```bash
git add . && git commit -m "message" && git push    # push to GitHub
vercel --prod                                        # deploy to Vercel
```

## Permissions
- Allow all git and vercel CLI commands
- Bypass permissions enabled for local dev

## Workflow
1. Plan features here in Claude Code (chat)
2. Edit files in VS Code with Claude extension
3. Push to GitHub via git
4. Deploy to Vercel via `vercel --prod`
