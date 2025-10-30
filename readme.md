# grainion - ion shell configuration for redox OS

**teamprecision06 (virgo ♍ / VI. the lovers)**  
*choose your shell with intention*

⚒️ https://github.com/teamprecision06/grainion ⚒️

---

## what are we building here?

imagine you've just booted redox OS for the first time.

you see a prompt. it says `user@redox#` or something similar.

**here's the question:** does your prompt *mean* something? or is it just... there?

**grainion** is about making your shell prompt *intentional*. we're going to configure ion (redox's default shell) to use the **λ (lambda)** prompt.

why lambda? hold that thought - we'll get there. first principles.

---

## what is redox OS?

let me ask you something: **why does an operating system need to be built on C code from the 1970s?**

it doesn't.

**redox OS** is a complete operating system written in **rust** from scratch. not "linux with rust userspace" - the *kernel itself* is rust.

### the redox philosophy:

**microkernel architecture:**
- kernel does *one thing*: message passing between processes
- everything else (drivers, filesystems, networking) runs in userspace
- if a driver crashes, kernel keeps running

**capability-based security:**
- no root user (seriously!)
- every process has explicit capabilities
- you can't accidentally `sudo rm -rf /` because there's no `sudo`

**scheme-based resources:**
- `file://` for filesystem
- `network://` for networking
- `time://` for time services
- everything is a URL, not a file

does this sound familiar? it's how the web works. **redox applies web architecture to OS design.**

---

## what is ion shell?

redox comes with **ion** - a modern shell written in rust.

**here's what makes ion different:**

**it's NOT bash:**
- no heredocs (use echo or redirection)
- cleaner syntax (`let VAR = value` not `export VAR=value`)
- no decades of POSIX cruft

**it's fast:**
- rust implementation
- minimal memory footprint
- startup time measured in milliseconds

**it's simple:**
- one config file: `~/.config/ion/initrc`
- read it once, understand it completely
- no plugin system bloat

**think about it:** when was the last time you *understood* your shell's entire configuration?

with ion, you can.

---

## why the λ (lambda) prompt?

okay, here's where we get to the heart of it.

your shell prompt is the *first thing you see* every time you open a terminal. you see it hundreds of times a day.

**what does it communicate?**

most prompts say: `$` or `#` or `%` or `>`

these are... arbitrary. they don't *mean* anything.

**λ (lambda) means something:**

### 1. functional programming

lambda represents a function. in scheme (which we use with steel lisp):

```scheme
(lambda (x) (* x 2))
; a function that doubles its input
```

every time you see **λ**, you're reminded: *functions are values. computation is transformation.*

### 2. lambda calculus

in the 1930s, alonzo church invented lambda calculus - a mathematical system that can express *any* computation.

```
λx.x         ; identity: returns input unchanged
λx.λy.x      ; constant: returns first argument
λf.λx.f(f x) ; apply function twice
```

**this is the foundation of all programming.** your prompt reminds you of this.

### 3. minimalism with meaning

compare:
- `user@hostname:/long/path/here$` - cluttered, context-heavy
- `λ` - one character, infinite depth

**you already know** what user you are. you already know what machine this is.

**what you need to remember** is that you're working with *functions*, with *transformations*, with *lambda*.

---

## the sovereignty question

let me ask you something deeper.

**do you understand your operating system?**

not "can you use it" - **do you understand how it works?**

linux kernel: **28 million lines of code**  
you'll never read it all. nobody has.

redox kernel: **~100,000 lines of code**  
you *could* read this. in a few weeks of dedicated study.

**this matters** because:

if you don't understand your OS, you don't *own* it. you're *renting* infrastructure you can't audit, can't modify, can't trust.

**sovereignty isn't just about self-hosting.** it's about *comprehension*.

**grainion is tiny:**
- one config file (~60 lines)
- read it in 5 minutes
- understand it completely
- modify it however you want

this is what **sovereign computing** means.

---

## installation

### step 1: boot redox OS

you need redox running. see our getting-started guide:
- download redox 0.9.0 stable
- boot in QEMU (1GB RAM is plenty)
- log in (user: `user`, password: empty)

### step 2: create ion config directory

```ion
mkdir -p ~/.config/ion
```

**what's happening here?**

ion looks for `~/.config/ion/initrc` at startup. if it exists, ion runs it.

(like `.bashrc` but in the XDG standard location - `~/.config/` for configs)

### step 3: create minimal config

since redox 0.9.0 doesn't have networking yet, we'll type this manually:

```ion
echo "let PROMPT = \"λ \"" >> ~/.config/ion/initrc
echo "echo \"λ grainion loaded ⚒️\"" >> ~/.config/ion/initrc
```

**line by line breakdown:**

**`let PROMPT = "λ "`**
- `let` creates a variable (ion syntax)
- `PROMPT` is ion's prompt variable
- `"λ "` is our prompt: lambda + space

**`echo "..."`**
- prints greeting when shell starts
- reminds you grainion is active

### step 4: restart ion

open a new terminal or type `ion` to start a new shell.

**you should see:**

```ion
λ grainion loaded ⚒️
λ
```

**beautiful.** ⚒️

---

## what you just did

pause for a moment.

**you just:**
1. configured a shell from scratch
2. chose a meaningful prompt
3. made it yours

**you didn't:**
1. install a plugin manager
2. copy someone's dotfiles blindly
3. download 50MB of themes

**this is the difference between:**
- **consumption** (using someone else's config)
- **creation** (understanding and building your own)

---

## full configuration (template/initrc)

when you're ready for the complete setup:

```ion
# grainion - ion shell configuration for redox OS
# teamprecision06 (virgo / the lovers)
# "choose your shell with intention"

# --------------------
# THE λ PROMPT
# --------------------
let PROMPT = "λ "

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

# navigation shortcuts
alias grain = 'cd ~/grain'
alias g6 = 'cd ~/grain/teamprecision06'

# --------------------
# GREETING
# --------------------
echo "λ grainion loaded ⚒️"
echo "teamprecision06 - choose your shell with intention"
```

**read through this.** does every line make sense?

if not, that's good - it means you're thinking critically. ask questions. understand *why*.

---

## the steel connection

you might notice: several aliases reference **steel**.

**what is steel?**

steel is a scheme (lisp dialect) implementation written in rust. it's:
- **fast** (rust implementation)
- **embeddable** (can be used as scripting language)
- **functional** (lambda calculus in practice!)

**why does this matter for redox?**

```
redox (rust OS)
  ↓
ion (rust shell)
  ↓
steel (rust lisp)
  ↓
grain (steel modules)
```

**entire stack is rust.** you can read *all* of it. you can understand *all* of it.

**this is sovereignty.**

---

## ion vs bash: what you need to know

you're probably coming from bash/zsh. here are the key differences:

### variables

```bash
# bash:
export VAR="value"

# ion:
let VAR = "value"
```

**why?** ion's syntax is clearer. `let` explicitly creates a variable. `=` uses spaces (like math).

### conditionals

```bash
# bash:
if [ -f file ]; then
    echo "exists"
fi

# ion:
if exists file
    echo "exists"
end
```

**why?** ion drops the `[ ]` bracket syntax. uses actual words: `exists`, `not`, `and`, `or`.

### no heredocs

```bash
# bash:
cat << 'EOF'
multiple lines
of text
EOF

# ion:
# use echo or redirection instead
echo "line 1" > file
echo "line 2" >> file
```

**why?** ion is simpler. fewer features, clearer mental model.

---

## redox schemes: a new way to think

in linux, "everything is a file". in redox, **everything is a scheme**.

**what does this mean?**

```bash
# linux:
/dev/sda1          # block device (file-like)
/proc/cpuinfo      # process info (file-like)
/sys/class/net     # network info (file-like)

# redox:
file:///           # actual files
time://            # time service (not a file!)
network://         # network stack (not a file!)
```

**why does this matter?**

in linux, everything being a file is a **lie**. you can't `cat /dev/sda1` and get meaningful output. it's a device, not a file.

in redox, schemes are **honest**. if it's `file://`, it's a file. if it's `time://`, it's a service.

**think about it:** which is clearer?

---

## configuration as philosophy

your shell config reflects your values.

**what does grainion value?**

**1. intentionality**
- every line means something
- no cargo-culted config
- you understand what you're running

**2. minimalism**
- 60 lines total
- no plugins, no frameworks
- just ion + your choices

**3. educational**
- comments explain *why*, not just *what*
- encourages reading the source
- asks questions, prompts thinking

**4. functional**
- λ prompt reminds you: functions are values
- steel integration: lisp in practice
- lambda calculus foundations

**5. sovereign**
- you can read all of it
- you can modify all of it
- you own your environment

---

## extending grainion

**here's a challenge for you:**

grainion is intentionally minimal. what would *you* add?

**some ideas:**

**show current directory?**
```ion
let PROMPT = "λ $PWD > "
# do you want this? or is it clutter?
```

**show git branch?**
```ion
# ion can run commands in prompts
let PROMPT = "λ $(git branch --show-current) "
# useful? or distracting?
```

**color?**
```ion
# ion supports ANSI colors
let PROMPT = "\x1b[32mλ\x1b[0m "  # green lambda
# adds value? or just decoration?
```

**there's no right answer.** the question is: **what serves your workflow?**

---

## the grain network vision

grainion is part of a larger system: **grain network**.

**the stack:**

```
hardware (framework 16 laptop)
  ↓
hypervisor (QEMU/KVM for testing)
  ↓
OS (redox - rust microkernel)
  ↓
shell (ion - rust shell)
  ↓
lisp (steel - rust scheme)
  ↓
modules (grain - steel libraries)
  ↓
applications (built in steel/rust)
  ↓
sovereignty (you understand it all)
```

**grainion is layer 4:** shell configuration.

**but it connects to everything:**
- ion is redox's shell (layer 3)
- steel runs in ion (layer 5)
- grain modules use steel (layer 6)

**each layer is:**
- **readable** (you can study the source)
- **modifiable** (you can change behavior)
- **educational** (designed to teach)

---

## team 06: precision and love

grainion is part of **teamprecision06** (virgo ♍ / VI. the lovers).

**what does this mean?**

**virgo energy:** precision, discernment, care  
**the lovers:** conscious choice, sacred union

**team 06 modules:**
- **grainenvvars** - environment variables (choose your config)
- **grainion** - shell config (choose your prompt) ← you are here
- **clojure-s6** - process supervision (choose your services)
- **clojure-sixos** - os integration (choose your system)

**the theme:** every layer is a **choice**.

you're not just "using a shell" - you're **choosing your interface**.  
you're not just "setting a prompt" - you're **declaring your philosophy**.

**the lovers tarot card** asks: what will you choose?

**grainion answers:** λ (lambda). function. transformation. sovereignty.

---

## questions to consider

let me leave you with some questions. no right answers - just reflection.

**1. what does your prompt communicate?**

if someone sees your terminal, what does your prompt tell them about how you think?

**2. do you understand your tools?**

can you explain how your shell works? not just use it - *explain* it?

**3. what is essential?**

if you had to rebuild your config from scratch, what would you keep? what would you drop?

**4. why lambda?**

seriously - why *this* symbol? what does it mean to you?

**5. what is sovereignty worth?**

how much time would you invest to understand your entire stack?

---

## next steps

**if you're just getting started:**
1. boot redox OS
2. install minimal grainion (3 lines!)
3. use it for a day
4. notice how λ makes you think differently

**if you're ready to go deeper:**
1. read the full `template/initrc`
2. understand every line
3. modify it - make it yours
4. study ion shell docs
5. read redox kernel source

**if you want to contribute:**
1. fork grainion
2. add your modifications
3. share what you learned
4. help others understand

---

## resources

**redox OS:**
- book: https://doc.redox-os.org/book/
- source: https://gitlab.redox-os.org/redox-os/redox
- chat: https://chat.redox-os.org/

**ion shell:**
- manual: https://doc.redox-os.org/ion-manual/
- source: https://gitlab.redox-os.org/redox-os/ion

**steel lisp:**
- github: https://github.com/mattwparas/steel
- docs: https://mattwparas.github.io/steel/

**grain network:**
- team 06: https://github.com/teamprecision06
- team 02: https://github.com/teamtreasure02
- team 12: https://github.com/kae3g/teamkae3gtravel12

---

## final reflection

you've read this far. that means something.

**most people don't read documentation.** they copy commands, paste them, hope they work.

**you're different.** you want to *understand*.

**grainion is for you.**

it's minimal because understanding beats features.  
it's intentional because philosophy beats convenience.  
it's educational because sovereignty beats dependency.

**the λ prompt asks you every time you open a terminal:**

*are you transforming? are you creating? are you understanding?*

**or are you just consuming?**

choose wisely. ⚒️

---

**teamprecision06 (virgo ♍ / VI. the lovers)**  
**ion shell for redox OS**

⚒️ **now == next + 1** ⚒️

---

## license

dual-licensed under your choice of:
- **mit license** - see [license-mit.md](license-mit.md)
- **apache license 2.0** - see [license-apache.md](license-apache.md)

you may use this software under either license, or under any other permissive open source license of your choosing, provided you include attribution to the original authors.

**we believe in maximum freedom for users and developers!** ⚒️

permissive use allowed for all use cases with attribution - commercial, personal, educational, any purpose. fork it, modify it, learn from it, build with it.
