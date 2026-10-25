New-NetFirewallRule -DisplayName "TV4All Backend Port 8001" `
                    -Direction Inbound `
                    -LocalPort 8001 `
                    -Protocol TCP `
                    -Action Allow