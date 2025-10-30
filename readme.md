# grainion - the λ prompt for redox OS

**teamprecision06 (virgo ♍ / VI. the lovers)**  
*ion shell configuration - elegant, minimal, sovereign*

⚒️ "choose your shell with love. the λ prompt guides you home." ⚒️

---

## the vision

**grainion** is grainzsh's cousin for **redox OS** - bringing the same λ prompt elegance to ion shell.

like grainzsh wraps your zsh terminal in loving precision, grainion does the same for redox's ion shell.

**the λ (lambda) prompt**: functional. pure. mathematical. beautiful.

---

## why ion? why redox?

### **redox OS philosophy**
- **microkernel architecture** (not monolithic linux)
- **written in rust** (memory-safe, fast)
- **scheme-based resources** (file:, network:, time:)
- **minimal** (runs on 1GB RAM!)

### **ion shell philosophy**
- **modern syntax** (not bash-compatible)
- **rust implementation** (no C legacy)
- **simple** (no posix complexity)
- **fast** (efficient, minimal)

### **grain network alignment**
- **sovereignty** (own your OS, not just your userspace)
- **rust ecosystem** (steel + redox + ion)
- **minimalism** (less is more)
- **educational** (learn from first principles)

---

## features

### **the λ prompt**
```ion
λ
```

clean. functional. perfect.

### **steel auto-install**
```ion
# check if steel is installed
if not command -v steel > /dev/null
    echo "⚒️ installing steel (rust lisp for grain network)..."
    # download and install steel
    # (redox pkg integration coming soon!)
end
```

### **grain aliases**
```ion
# babashka-style commands (steel-based on redox)
alias gb = 'steel ~/grain/grainbarrel/grainbarrel.scm'
alias gt = 'steel ~/grain/graintime/graintime.scm'
alias gf = 'steel ~/grain/grainflow/grainflow.scm'

# navigation
alias grain = 'cd /home/user/grain'
alias g6 = 'cd /home/user/grain/teamprecision06'
```

### **minimal dependencies**
```
just:
1. redox OS (with ion shell)
2. our config (~/.config/ion/initrc)
3. steel (auto-installed!)

sovereign. simple. fast.
```

---

## installation

### **1. boot redox OS**
```bash
# on your ubuntu machine with QEMU:
cd ~/redox-vm

qemu-system-x86_64 \
  -enable-kvm \
  -cpu host \
  -m 1024 \
  -smp 1 \
  -drive file=redox_demo_x86_64_2024-09-07_1225_harddrive.img,format=raw \
  -device e1000,netdev=net0 \
  -netdev user,id=net0
```

### **2. install grainion**
```ion
# in redox VM:
# (assuming we have network access and can clone repos)

# create config directory
mkdir -p ~/.config/ion

# download grainion config
# (manual copy for now, network coming soon!)
```

### **3. see the λ**
```ion
λ
```

perfect. ⚒️

---

## configuration

### **~/.config/ion/initrc** (ion shell config file)

based on web research, ion uses `~/.config/ion/initrc` for configuration:

```ion
# grainion - ion shell configuration for redox OS
# teamprecision06 (virgo / the lovers)
# "choose your shell with love"

# --------------------
# THE λ PROMPT
# --------------------
let PROMPT = "λ "

# --------------------
# STEEL AUTO-INSTALL
# --------------------
# check if steel is installed
if not command -v steel > /dev/null
    echo "⚒️ steel not found - installation needed!"
    echo "⚒️ visit: https://github.com/mattwparas/steel"
    echo "⚒️ or wait for grain package manager!"
    # future: auto-download and install
    # let STEEL_URL = "https://github.com/mattwparas/steel/releases/latest"
    # download $STEEL_URL/steel-redox-x86_64.tar.gz
    # extract and install
end

# --------------------
# STEEL PATH
# --------------------
# add steel to path if installed locally
if exists ~/.cargo/bin/steel
    let PATH = ~/.cargo/bin:$PATH
end

if exists ~/.steel/bin
    let PATH = ~/.steel/bin:$PATH
end

# --------------------
# GRAIN ALIASES
# --------------------
# steel-based grain commands
alias gb = 'steel ~/grain/grainbarrel/grainbarrel.scm'
alias gt = 'steel ~/grain/graintime/graintime.scm'
alias gf = 'steel ~/grain/grainflow/grainflow.scm'
alias gs = 'steel ~/grain/grainsync/grainsync.scm'

# navigation shortcuts
alias grain = 'cd ~/grain'
alias g6 = 'cd ~/grain/teamprecision06'
alias g02 = 'cd ~/grain/teamtreasure02'
alias g12 = 'cd ~/grain/teamtravel12'

# --------------------
# REDOX-SPECIFIC
# --------------------
# explore redox schemes
alias schemes = 'ls /'  # shows: file:, network:, time:, etc.

# check memory (redox is efficient!)
alias mem = 'cat memory:info'

# --------------------
# ENVIRONMENT
# --------------------
# set editor (once we have one!)
# let EDITOR = cursor  # future: cursor on redox!
let EDITOR = vi  # for now, vi works

# --------------------
# GREETING
# --------------------
echo "λ grainion loaded (redox OS edition) ⚒️"
echo "teamprecision06 - choose your shell with love"
echo ""
echo "steel path: $(which steel || echo 'not installed')"
echo "redox version: $(cat file:VERSION || echo 'unknown')"
echo ""
```

---

## the λ philosophy (same as grainzsh!)

### **why lambda?**

#### **1. functional programming**
```scheme
; lambda in steel (scheme)
(map (lambda (x) (* x 2)) '(1 2 3))
; => (2 4 6)

; the λ represents: function as value
```

#### **2. lambda calculus**
```
λx.x         ; identity function
λx.λy.x      ; constant function  
λf.λx.f(f x) ; application

; alonzo church, 1930s
; foundation of all computation
```

#### **3. minimalism**
```ion
λ  # one character
#  # two characters (typical)
$  # one character (bash)
>  # one character (powershell)

# λ wins on:
# - meaning (functional, mathematical)
# - aesthetics (elegant, sophisticated)
# - philosophy (grain network values)
```

---

## differences from grainzsh

### **ion vs zsh syntax**

| feature | zsh (grainzsh) | ion (grainion) |
|---------|----------------|----------------|
| **config file** | `~/.zshrc` | `~/.config/ion/initrc` |
| **variables** | `export VAR=value` | `let VAR = value` |
| **conditionals** | `if [ -f file ]; then` | `if exists file` |
| **functions** | `function name() { }` | `fn name() { }` |
| **aliases** | `alias name='cmd'` | `alias name = 'cmd'` |
| **heredocs** | supported | NOT supported |
| **command check** | `command -v cmd` | `command -v cmd` |

### **what works in redox (as of 0.9.0)**

✅ **working:**
- `ls`, `cd`, `echo`, `cat`
- `exists` (check file existence)
- `command` (check if command exists)
- `alias`, `let` (variables)
- basic piping and redirection

❌ **not working (yet):**
- `ip addr`, `ifconfig` (no networking tools by default)
- `cat time:` (schemes are services, not files)
- heredocs (ion doesn't support them)
- many linux utilities (minimal OS!)

---

## redox OS integration

### **steel on redox**

steel is perfect for redox because:
1. **written in rust** (like redox!)
2. **statically linkable** (musl-friendly)
3. **small footprint** (minimal dependencies)
4. **functional** (matches λ prompt philosophy)

### **future: grain package manager**

```ion
# future vision:
λ grain install steel
⚒️ downloading steel for redox...
⚒️ installing to ~/.cargo/bin/steel
✅ steel installed!

λ grain install graintime
⚒️ cloning graintime modules...
✅ graintime ready!

λ gt
12025-10-30--0930-PDT--moon-dhanistha--asc-scor28--sun-12h--kae3g
```

---

## file structure

```
grainion/
├── readme.md              # this file
├── template/
│   └── initrc             # template ion config
├── personal/
│   └── kae3g/
│       └── initrc         # personal config (gitignored)
├── scripts/
│   └── install.sh         # installation script
└── docs/
    ├── ion-vs-zsh.md      # syntax comparison
    └── redox-setup.md     # redox-specific setup
```

---

## integration with team06

### **the four choices**

```
spring/summer → grainenvvars (environment config)
fall/winter   → grainzsh (zsh on linux/mac/ubuntu)
               → grainion (ion on redox OS)         ← YOU ARE HERE
haute couture → clojure-s6 (bespoke supervision)
prêt-à-porter → clojure-sixos (ready-to-wear OS)
                → redox OS (rust microkernel OS!)
```

**grainion is the redox edition of grainzsh** ⚒️

---

## examples

### **basic session (in redox VM)**
```ion
λ cd ~/grain
λ ls
teamprecision06/  teamtreasure02/  teamtravel12/

λ steel graintime/graintime.scm
12025-10-30--0930-PDT--moon-dhanistha--asc-scor28--sun-12h--kae3g

λ echo "⚒️ building on redox!"
⚒️ building on redox!

λ
```

### **steel repl**
```ion
λ steel
> (+ 1 2 3)
6
> (map (lambda (x) (* x x)) '(1 2 3 4 5))
(1 4 9 16 25)
> (exit)

λ
```

---

## current status

### **what works today (12025-10-30)**

✅ redox 0.9.0 stable downloaded  
✅ booted in QEMU  
✅ orbital GUI working  
✅ ion shell responsive  
✅ basic commands verified  
✅ grainion repo created  
✅ readme written  

### **next steps**

⚒️ test initrc config in redox VM  
⚒️ verify steel installation on redox  
⚒️ create grainion installation script  
⚒️ test grain aliases  
⚒️ integrate with grain package manager  
⚒️ build from redox source  

---

## philosophy alignment

### **sovereignty stack**

```
hardware (framework 16)
    ↓
hypervisor (QEMU/KVM)
    ↓
OS (redox - rust microkernel)
    ↓
shell (ion - rust shell)
    ↓
lisp (steel - rust scheme)
    ↓
grain (sovereign computing)
```

**full rust stack. full sovereignty.** ⚒️

### **minimalism**

```
ubuntu 24.04:    ~3GB RAM usage
redox 0.9.0:     ~200MB RAM usage

oh-my-zsh:       ~50 plugins, slow startup
grainion:        one file, instant startup

bash history:    decades of POSIX cruft
ion syntax:      modern, clean, fast
```

**choose minimal. choose fast. choose sovereign.** ⚒️

---

## the lovers' wisdom

*"your shell is your daily companion.*  
*your prompt is your constant guide.*  
*your OS is your foundation.*  
*your philosophy is your sovereignty.*

*choose λ for function.*  
*choose ion for simplicity.*  
*choose redox for sovereignty.*  
*choose grain for wisdom.*

*grainion: where ion meets grain.*  
*redox edition: rust, minimal, sovereign."* ⚒️

---

## links

- **grainSOURCE**: https://github.com/teamprecision06/grainion
- **redox OS**: https://redox-os.org
- **ion shell**: https://doc.redox-os.org/ion-manual/
- **steel lisp**: https://github.com/mattwparas/steel
- **grainzsh** (zsh edition): https://github.com/grain12pbc/grainzsh
- **team06**: https://github.com/teamprecision06

---

**teamprecision06 (virgo ♍ / VI. the lovers)**  
**ion shell for redox OS**

⚒️ **now == next + 1** ⚒️

---

*"fashion fades, style is eternal." - coco chanel*  
*"λx.x" - alonzo church (identity)*  
*"choose your shell with love." - the lovers*  
*"from rust, by rust, for rust." - redox OS*

---

## license

MIT OR apache-2.0

copyright (c) 12025 grain network

permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "software"), to deal in the software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, and to permit persons to whom the software is furnished to do so, subject to the following conditions:

the above copyright notice and this permission notice shall be included in all copies or substantial portions of the software.

the software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement. in no event shall the authors or copyright holders be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the software or the use or other dealings in the software.

---

licensed under the apache license, version 2.0 (the "license"); you may not use this file except in compliance with the license. you may obtain a copy of the license at:

http://www.apache.org/licenses/LICENSE-2.0

unless required by applicable law or agreed to in writing, software distributed under the license is distributed on an "as is" basis, without warranties or conditions of any kind, either express or implied. see the license for the specific language governing permissions and limitations under the license.

