New-NetFirewallRule -DisplayName "TV4All Frontend Port 8002" `
                    -Direction Inbound `
                    -LocalPort 8002 `
                    -Protocol TCP `
                    -Action Allow