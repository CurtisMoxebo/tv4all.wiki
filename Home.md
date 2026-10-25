# 1. Grant the runner service (NETWORK SERVICE) Full Control over the entire repository
icacls "C:\Projects\tv4all" /grant "NETWORK SERVICE:(OI)(CI)F" /T

# 2. Clear any accidental Read-Only attributes on files
attrib -r "C:\Projects\tv4all\*.*" /s /d



cd C:\Projects\tv4all
git clean -fd
git fetch origin
git reset --hard origin/main