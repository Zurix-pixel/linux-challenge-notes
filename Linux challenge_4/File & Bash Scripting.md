# Linux File Management, Find, Sed, Tar & Bash Scripting

## 1. Check `/opt/` Directory

```bash
ls /opt/
```

- `ls` — Directory ထဲမှာရှိတဲ့ files နဲ့ directories တွေကို ပြသပေးတယ်။
- `/opt/` — Optional application software တွေထားလေ့ရှိတဲ့ directory ဖြစ်တယ်။

## 2. Find and Copy Hidden Files

```bash
mkdir -p /opt/appdata/hidden
```

- `mkdir` — Directory အသစ်ဖန်တီးတယ်။
- `-p` — Parent directories မရှိသေးရင်ပါ တစ်ခါတည်းဖန်တီးပေးတယ်။ Directory ရှိပြီးသားဖြစ်ရင် error မပြဘူး။
- `/opt/appdata/hidden` — ဖိုင်တွေသိမ်းမယ့် destination directory ဖြစ်တယ်။

```bash
find /home/bob/preserved/ -type f -name ".*" -exec cp "{}" /opt/appdata/hidden/ \;
```

**Command ရှင်းလင်းချက်**

- `find` — Files နဲ့ directories တွေကို ရှာဖွေတယ်။
- `/home/bob/preserved/` — ရှာဖွေမယ့် starting directory။
- `-type f` — Regular files တွေကိုပဲ ရွေးတယ်။
- `-name ".*"` — နာမည်အစမှာ `.` ပါတဲ့ hidden files တွေကို ရွေးတယ်။
- `-exec` — ရှာတွေ့တဲ့ file တစ်ခုချင်းစီအပေါ် command တစ်ခု run လုပ်တယ်။
- `cp` — File ကို copy လုပ်တယ်။
- `"{}"` — `find` က ရှာတွေ့တဲ့ file path ကို ကိုယ်စားပြုတယ်။
- `\;` — `-exec` command အဆုံးသတ်ကြောင်း ပြတယ်။

```bash
ls -a /opt/appdata/hidden/
```

- `-a` — Hidden files အပါအဝင် file အားလုံးကို ပြတယ်။

## 3. Find and Copy Non-hidden Files

```bash
mkdir -p /opt/appdata/files
```

Non-hidden files တွေကို ရှာပြီး copy လုပ်ရန် -

```bash
find /home/bob/preserved/ -type f ! -name ".*" -exec cp "{}" /opt/appdata/files/ \;
```

**အရေးကြီးတဲ့အချက်**

မူရင်း command ထဲက `-name "!."` ဟာ non-hidden files ရွေးဖို့ မှန်ကန်တဲ့ syntax မဟုတ်ပါဘူး။

ပြင်ထားတဲ့ command မှာ -

- `!` — နောက်က condition ကို ပြောင်းပြန်သတ်မှတ်တယ် (NOT)။
- `-name ".*"` — Hidden files ကို ရွေးတဲ့ condition။
- `! -name ".*"` — Hidden files မဟုတ်တဲ့ files တွေကို ရွေးတယ်။
- `-type f` — Regular files တွေကိုပဲ ရွေးတယ်။

```bash
ls /opt/appdata/files/
```

Directory ထဲက files တွေကို ကြည့်တယ်။

## 4. Find Files Containing Lines Ending with `t` and Delete Them

```bash
find /opt/appdata/ -type f -exec grep -l 't$' "{}" \; -delete
```

**Command ရှင်းလင်းချက်**

- `find /opt/appdata/` — `/opt/appdata/` အောက်မှာ ရှာတယ်။
- `-type f` — Regular files တွေကိုပဲ ရွေးတယ်။
- `grep` — File ထဲက စာသားတွေကို ရှာတယ်။
- `-l` — ကိုက်ညီတဲ့ line ရှိတဲ့ filename ကိုပဲ ပြတယ်။
- `'t$'` — Line ရဲ့ နောက်ဆုံးမှာ `t` ရှိရမယ်။
- `-delete` — `grep` မှာ match ဖြစ်တဲ့ files တွေကို ဖျက်တယ်။

**ဥပမာ**

```text
hello t
cat
test
```

`t$` နဲ့ဆိုရင် `t` နဲ့ဆုံးတဲ့ line တွေကို ရှာတယ်။

> သတိပြုရန် - ဒီ command က match ဖြစ်တဲ့ files တွေကို အမှန်တကယ် ဖျက်ပစ်ပါတယ်။ မဖျက်ခင် စစ်ချင်ရင် အောက်ပါ command ကို အရင် run ပါ။

```bash
find /opt/appdata/ -type f -exec grep -l 't$' "{}" \;
```

## 5. Replace `yes` with `no`

```bash
find /opt/appdata/ -type f -exec sed -i 's/\<yes\>/no/g' "{}" \;
```

**Command ရှင်းလင်းချက်**

- `find` — Files တွေကို ရှာတယ်။
- `-type f` — Regular files တွေကိုပဲ ရွေးတယ်။
- `sed` — Text ကို ပြင်ဆင်တယ်။
- `-i` — Original file ထဲမှာပဲ တိုက်ရိုက်ပြင်တယ်။
- `s/old/new/` — `old` ကို `new` နဲ့ အစားထိုးတယ်။
- `\<yes\>` — သီးခြားစကားလုံး `yes` ကိုပဲ ရှာတယ်။
- `no` — အစားထိုးမယ့် စာသား။
- `g` — Line တစ်ကြောင်းထဲမှာ match အားလုံးကို အစားထိုးတယ်။

**ဥပမာ**

Before:

```text
yes
yesterday
say yes please
```

After:

```text
no
yesterday
say no please
```

`\ <` နဲ့ `\ >` (space မပါဘဲ `\<` နှင့် `\>`) က GNU sed မှာ word boundary ကို ကိုယ်စားပြုတယ်။

### Verify `yes` and `no`

```bash
find /opt/appdata/ -type f -exec grep -l 'yes' "{}" \;
```

- `yes` ပါနေသေးတဲ့ files တွေရဲ့ filename ကို ပြတယ်။
- Output မရှိရင် `yes` ကို မတွေ့တာဖြစ်နိုင်တယ်။

```bash
find /opt/appdata/ -type f -exec grep -l 'no' "{}" \;
```

- `no` ပါတဲ့ files တွေကို ပြတယ်။

မူရင်း command ထဲက `/opr/appdata/` ဟာ typo ဖြစ်လို့ `/opt/appdata/` လို့ ပြင်ထားပါတယ်။ `-name "&"` ကလည်း filename `&` ကိုသာ ရှာတာဖြစ်လို့ ဒီနေရာမှာ မလိုအပ်ပါဘူး။

## 6. Replace `raw` with `processed` (Case-insensitive)

```bash
find /opt/appdata/ -type f -exec sed -i 's/\<raw\>/processed/ig' "{}" \;
```

ဒီ command က `raw` ဆိုတဲ့ word ကို `processed` နဲ့ အစားထိုးတယ်။

- `i` — Case-insensitive ဖြစ်တယ်။ `raw`, `RAW`, `Raw` စတာတွေကို ရှာနိုင်တယ်။
- `g` — Line တစ်ကြောင်းထဲက match အားလုံးကို အစားထိုးတယ်။
- `\<raw\>` — သီးခြား word `raw` ကိုပဲ ရွေးတယ်။

### Verify the replacement

```bash
find /opt/appdata/ -type f -exec grep -l 'raw' "{}" \;
```

`raw` ပါနေသေးတဲ့ files တွေကို ပြတယ်။

```bash
find /opt/appdata/ -type f -exec grep -l 'processed' "{}" \;
```

`processed` ပါတဲ့ files တွေကို ပြတယ်။

## 7. Set Sticky Bit on Directory

```bash
chmod +t /opt/appdata/
```

- `chmod` — File/Directory permissions ပြောင်းတယ်။
- `+t` — Sticky bit ကို ထည့်တယ်။

Sticky bit ကို shared directory တွေမှာ အသုံးပြုတယ်။ Directory ထဲမှာ user အများကြီးက files တွေ ဖန်တီးနိုင်ပေမယ့် ပုံမှန်အားဖြင့် file ပိုင်ရှင်၊ directory ပိုင်ရှင် သို့မဟုတ် root ကသာ file ကို ဖျက်ခြင်း၊ rename လုပ်ခြင်း ပြုလုပ်နိုင်တယ်။

```bash
ls -ld /opt/appdata/
```

- `-l` — Long listing format။
- `-d` — Directory အတွင်းကိုမပြဘဲ directory ကိုယ်တိုင်ရဲ့ information ကို ပြတယ်။

Permission ရဲ့ နောက်ဆုံးနေရာမှာ `t` ကို တွေ့ရမယ်။

ဥပမာ -

```text
drwxrwxr-t
```

## 8. Create Compressed Archive

```bash
tar -zcvf /opt/appdata.tar.gz -C /opt appdata/
```

**Command ရှင်းလင်းချက်**

- `tar` — Files နဲ့ directories တွေကို archive လုပ်တယ်။
- `-z` — gzip နဲ့ compress လုပ်တယ်။
- `-c` — Archive အသစ်ဖန်တီးတယ်။
- `-v` — လုပ်ဆောင်နေတဲ့ files တွေကို ပြတယ်။
- `-f` — Archive filename ကို သတ်မှတ်တယ်။
- `/opt/appdata.tar.gz` — ဖန်တီးမယ့် archive file။
- `-C /opt` — Archive လုပ်မယ့်အခါ `/opt` directory ထဲကို အရင်ဝင်တယ်။
- `appdata/` — Archive လုပ်မယ့် directory။

```bash
ls /opt/
```

Archive file ရှိမရှိ စစ်တယ်။

```bash
tar -tzf /opt/appdata.tar.gz
```

Archive ထဲက files တွေကို extract မလုပ်ဘဲ စစ်ကြည့်နိုင်တယ်။

## 9. Change Archive Ownership and Permissions

```bash
chown bob: /opt/appdata.tar.gz
```

- `chown` — File owner ပြောင်းတယ်။
- `bob` — Owner အသစ်။
- `:` — Group ကိုလည်း သတ်မှတ်နိုင်ကြောင်း ပြတယ်။
- `bob:` — Owner ကို `bob` ပြောင်းပြီး group ကို `bob` ရဲ့ primary group သို့ ပြောင်းတယ်။

```bash
chmod 440 /opt/appdata.tar.gz
```

Permission `440` ရဲ့ အဓိပ္ပာယ် -

| Permission | Value | Meaning |
|---|---:|---|
| Owner | 4 | Read |
| Group | 4 | Read |
| Others | 0 | No permission |

ထို့ကြောင့် owner နဲ့ group က ဖတ်နိုင်ပြီး write/execute မလုပ်နိုင်ပါဘူး။

```bash
ls -l /opt/appdata.tar.gz
```

Owner, group နဲ့ permissions ကို စစ်တယ်။

## 10. Create Symbolic Link

```bash
ln -s /opt/appdata.tar.gz /home/bob/appdata.tar.gz
```

- `ln` — Link ဖန်တီးတယ်။
- `-s` — Symbolic link ဖန်တီးတယ်။
- `/opt/appdata.tar.gz` — Original file။
- `/home/bob/appdata.tar.gz` — Symbolic link အသစ်။

Symbolic link ဆိုတာ Original file ကို ညွှန်ပြတဲ့ link ဖြစ်တယ်။

```bash
ls -l /home/bob/
```

အောက်ပါပုံစံမျိုး တွေ့ရမယ် -

```text
appdata.tar.gz -> /opt/appdata.tar.gz
```

## 11. Create Bash Script

```bash
touch /home/bob/filter.sh
```

- `touch` — File အသစ်ဖန်တီးတယ်။ ရှိပြီးသား file ဖြစ်ရင် timestamp ကို update လုပ်တယ်။

```bash
vi /home/bob/filter.sh
```

`vi` editor နဲ့ file ကို ဖွင့်တယ်။

### Script Content

```bash
#!/bin/bash

tar -xzOf /opt/appdata.tar.gz | grep 'processed' > /home/bob/filtered.txt
```

**Line by line explanation**

#### `#!/bin/bash`

- Shebang လို့ခေါ်တယ်။
- ဒီ script ကို `/bin/bash` interpreter နဲ့ run လုပ်မယ်လို့ သတ်မှတ်တယ်။

#### `tar -xzOf /opt/appdata.tar.gz`

- `tar` — Archive ကို ဖတ်တယ်။
- `-x` — Extract mode။
- `-z` — gzip compressed archive ဖြစ်ကြောင်း သတ်မှတ်တယ်။
- `-O` — Extract လုပ်တဲ့ file contents တွေကို standard output (terminal output stream) ပေါ် ပို့တယ်။
- `-f` — Archive filename သတ်မှတ်တယ်။

#### `| grep 'processed'`

- `|` — Pipe ဖြစ်တယ်။ ဘယ်ဘက် command ရဲ့ output ကို ညာဘက် command ဆီ ပို့တယ်။
- `grep 'processed'` — `processed` ပါတဲ့ lines တွေကို ရွေးတယ်။

#### `> /home/bob/filtered.txt`

- `>` — Output ကို file ထဲသို့ ရေးတယ်။
- File မရှိသေးရင် ဖန်တီးတယ်။
- File ရှိပြီးသားဆိုရင် အရင် content ကို ဖျက်ပြီး အသစ်ရေးတယ်။

> မှတ်ချက် - `tar -O` က archive ထဲက regular files တွေရဲ့ content ကို standard output ဆီ ပို့တာဖြစ်လို့ ဒီ script မှာ archive ထဲက text files တွေကို စစ်ထုတ်တဲ့အလုပ် လုပ်နိုင်တယ်။ Archive ထဲမှာ binary files ပါရင် `grep` ကလည်း စစ်ဆေးမိနိုင်တာကို သတိထားပါ။

### Save and Exit `vi`

1. `Esc` — Insert mode ကနေ ထွက်တယ်။
2. `:wq` — Save လုပ်ပြီး ထွက်တယ်။
3. `Enter` — အတည်ပြုတယ်။

## 12. Run the Bash Script

```bash
cd /home/bob/
```

- `cd` — Directory ပြောင်းတယ်။

```bash
ls -l
```

Files နဲ့ permissions တွေကို ကြည့်တယ်။

```bash
chmod +x filter.sh
```

- `chmod` — Permission ပြောင်းတယ်။
- `+x` — Execute permission ထည့်တယ်။

```bash
./filter.sh
```

- `./` — လက်ရှိ directory ထဲက script ကို run လုပ်တယ်။
- `filter.sh` — Run လုပ်မယ့် script။

Script run ပြီးတဲ့အခါ `/home/bob/filtered.txt` ကို ဖန်တီးပေးမယ်။

```bash
cat filtered.txt
```

- `cat` — File content ကို ပြတယ်။
- `filtered.txt` — Script က ထုတ်ပေးထားတဲ့ output file။

**သတိပြုရန်:** မူရင်း command ထဲမှာ `cat filter.txt` လို့ ရေးထားပေမယ့် script က ဖန်တီးပေးတဲ့ file name က `filtered.txt` ဖြစ်လို့ `cat filtered.txt` လို့ ပြင်ရပါမယ်။

## 13. Complete Workflow

```bash
ls /opt/

mkdir -p /opt/appdata/hidden
find /home/bob/preserved/ -type f -name ".*" -exec cp "{}" /opt/appdata/hidden/ \;

mkdir -p /opt/appdata/files
find /home/bob/preserved/ -type f ! -name ".*" -exec cp "{}" /opt/appdata/files/ \;

find /opt/appdata/ -type f -exec grep -l 't$' "{}" \; -delete

find /opt/appdata/ -type f -exec sed -i 's/\<yes\>/no/g' "{}" \;
find /opt/appdata/ -type f -exec sed -i 's/\<raw\>/processed/ig' "{}" \;

chmod +t /opt/appdata/
ls -ld /opt/appdata/

tar -zcvf /opt/appdata.tar.gz -C /opt appdata/

chown bob: /opt/appdata.tar.gz
chmod 440 /opt/appdata.tar.gz

ln -s /opt/appdata.tar.gz /home/bob/appdata.tar.gz

touch /home/bob/filter.sh
vi /home/bob/filter.sh

chmod +x /home/bob/filter.sh
/home/bob/filter.sh

cat /home/bob/filtered.txt
```

## 14. Important Concepts to Remember

| Command | Purpose |
|---|---|
| `find` | Files ရှာဖွေခြင်း |
| `-type f` | Regular files ရွေးခြင်း |
| `-name ".*"` | Hidden files ရွေးခြင်း |
| `! -name ".*"` | Non-hidden files ရွေးခြင်း |
| `-exec` | ရှာတွေ့တဲ့ file ပေါ် command run ခြင်း |
| `grep -l` | Match ဖြစ်တဲ့ filename ပြခြင်း |
| `sed -i` | File ထဲက text ကို တိုက်ရိုက်ပြင်ခြင်း |
| `chmod +t` | Sticky bit ထည့်ခြင်း |
| `tar -zcvf` | gzip compressed archive ဖန်တီးခြင်း |
| `chown` | Owner ပြောင်းခြင်း |
| `chmod 440` | Owner/Group read-only permission |
| `ln -s` | Symbolic link ဖန်တီးခြင်း |
| `chmod +x` | Execute permission ထည့်ခြင်း |
| `./script.sh` | Script run ခြင်း |
| `>` | Output ကို file ထဲရေးခြင်း |
| `\|` | Command output ကို နောက် command ဆီ ပို့ခြင်း |

**File name suggestion:** `07-linux-file-management-find-tar-scripting.md`
