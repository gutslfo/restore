# Fresh Windows machine, one line in PowerShell:  irm gutslfo.github.io/restore | iex
# Gets git + GitHub CLI (repairing winget first when the machine ships an old one), signs in (browser + 2FA),
# pulls the private config repo and runs the real restore. Safe to rerun: every step skips what is already done.
# Stress-tested 2026-11-27 on the Dell factory image: its winget (v1.2) could not install anything, hence step 1.
$ProgressPreference = 'SilentlyContinue'
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12
function Sync-Path { $env:Path = [Environment]::GetEnvironmentVariable('Path', 'Machine') + ';' + [Environment]::GetEnvironmentVariable('Path', 'User') }
function Have($c) { [bool](Get-Command $c -ErrorAction SilentlyContinue) }
# Moving between Wi-Fi spots mid-restore (2026-11-27): wait for GitHub to answer again instead of failing.
# Write-Host, not Write-Output: the messages must not become part of the $true/$false this returns.
function Wait-Online([int]$Minutes = 30) {
    $until = (Get-Date).AddMinutes($Minutes); $said = $false
    while ((Get-Date) -lt $until) {
        try { Invoke-WebRequest 'https://github.com' -Method Head -UseBasicParsing -TimeoutSec 10 | Out-Null; if ($said) { Write-Host '  back online, continuing' }; return $true } catch { }
        if (-not $said) { Write-Host "  offline: waiting up to $Minutes min for the connection, just reconnect"; $said = $true }
        Start-Sleep 15
    }
    return $false
}
# A transfer stuck under 1 KB/s for 60 s is aborted, so a lost connection fails fast and gets retried.
$env:GIT_HTTP_LOW_SPEED_LIMIT = '1000'; $env:GIT_HTTP_LOW_SPEED_TIME = '60'
$admin = try { ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator) } catch { $false }

# 1. winget: missing, or too old to read today's catalog -> Microsoft's documented repair (WinGet.Client module).
function Winget-Ok {
    if (-not (Have winget)) { return $false }
    $v = "$((winget --version) 2>$null)"
    if ($v -notmatch '(\d+)\.(\d+)') { return $false }
    return ([int]$matches[1] -gt 1 -or [int]$matches[2] -ge 6)
}
if (-not (Winget-Ok)) {
    Write-Output 'Step 1/4: winget is missing or too old, updating it.'
    Write-Output '  It downloads a few hundred MB and shows nothing meanwhile: 10-15 min on slow Wi-Fi is normal.'
    Write-Output '  If asked about the "untrusted publisher" Microsoft Corporation, answer A.'
    try {
        Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.DesktopAppInstaller_8wekyb3d8bbwe -ErrorAction SilentlyContinue
        $scope = if ($admin) { 'AllUsers' } else { 'CurrentUser' }
        Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force -Scope $scope | Out-Null
        Install-Module -Name Microsoft.WinGet.Client -Repository PSGallery -Force -AllowClobber -Scope $scope -ErrorAction Stop | Out-Null
        Import-Module Microsoft.WinGet.Client -Force -ErrorAction Stop
        if ($admin) { Repair-WinGetPackageManager -Latest -Force -AllUsers | Out-Null } else { Repair-WinGetPackageManager -Latest -Force | Out-Null }
    } catch { Write-Output "  winget update failed ($_), will download Git and GitHub CLI directly instead" }
    Sync-Path
}

# 2. Git + GitHub CLI: winget first, then straight from their GitHub releases if winget still can't.
function From-GitHub([string]$repo, [string]$pattern) {
    $rel = Invoke-RestMethod "https://api.github.com/repos/$repo/releases/latest" -Headers @{ 'User-Agent' = 'gutslfo-restore' }
    $asset = $rel.assets | Where-Object { $_.name -match $pattern } | Select-Object -First 1
    if (-not $asset) { throw "no release file matching $pattern in $repo" }
    $file = Join-Path $env:TEMP $asset.name
    Invoke-WebRequest $asset.browser_download_url -OutFile $file -UseBasicParsing
    return $file
}
Write-Output 'Step 2/4: Git and GitHub CLI'
foreach ($p in @(@{ Cmd = 'git'; Id = 'Git.Git' }, @{ Cmd = 'gh'; Id = 'GitHub.cli' })) {
    if ((Have $p.Cmd) -or -not (Winget-Ok)) { continue }
    winget install -e --id $p.Id --silent --source winget --accept-source-agreements --accept-package-agreements
    Sync-Path
}
if (-not (Have git)) {
    Write-Output '  downloading Git from github.com/git-for-windows (click Yes on the admin prompt)'
    try {
        $f = From-GitHub 'git-for-windows/git' '^Git-[\d.]+-64-bit\.exe$'
        Start-Process $f -ArgumentList '/VERYSILENT /NORESTART /SP- /SUPPRESSMSGBOXES' -Verb RunAs -Wait
    } catch { Write-Output "  Git download failed: $_" }
    Sync-Path
}
if (-not (Have gh)) {
    Write-Output '  downloading GitHub CLI from github.com/cli (click Yes on the admin prompt)'
    try {
        $f = From-GitHub 'cli/cli' '_windows_amd64\.msi$'
        Start-Process msiexec.exe -ArgumentList "/i `"$f`" /qn /norestart" -Verb RunAs -Wait
    } catch { Write-Output "  GitHub CLI download failed: $_" }
    Sync-Path
}
# Paths over Windows' 260-character limit exist in some repos (2026-11-27: "Filename too long" on checkout).
if (Have git) { git config --global core.longpaths true }
if (-not ((Have git) -and (Have gh))) {
    Write-Output ''
    Write-Output 'STOP: Git or GitHub CLI is still missing. Install them by hand (git-scm.com, cli.github.com),'
    Write-Output 'open a new PowerShell and run the same line again:  irm gutslfo.github.io/restore | iex'
    return
}

# 3. GitHub sign-in (browser + 2FA), once.
Write-Output 'Step 3/4: GitHub sign-in'
gh auth status *> $null
if ($LASTEXITCODE -ne 0) { gh auth login --hostname github.com --web --git-protocol https }
gh auth status *> $null
if ($LASTEXITCODE -ne 0) { Write-Output 'STOP: GitHub sign-in did not finish. Run the same line again.'; return }
gh auth setup-git

# 4. The private config repo carries the real restore.
Write-Output 'Step 4/4: downloading gutslfo/claude-config and restoring'
$cfg = Join-Path $env:TEMP 'claude-config'
# A dropped connection mid-clone (seen 2026-11-27 when changing Wi-Fi) leaves a broken copy: start clean,
# wait until the connection is back, up to 5 tries.
$ok = $false
foreach ($try in 1..5) {
    if (-not (Wait-Online)) { break }
    if (Test-Path $cfg) { Remove-Item -Recurse -Force $cfg }
    gh repo clone gutslfo/claude-config $cfg
    $ok = ($LASTEXITCODE -eq 0) -and (Test-Path "$cfg\restore\restore.ps1")
    if ($ok) { break }
    if ($try -lt 5) { Write-Output "  download interrupted, retrying (try $($try + 1) of 5)"; Start-Sleep 5 }
}
if (-not $ok) { Write-Output 'STOP: could not download gutslfo/claude-config. Check the connection and run the same line again.'; return }
powershell -NoProfile -ExecutionPolicy Bypass -File "$cfg\restore\restore.ps1" -ConfigClone $cfg
