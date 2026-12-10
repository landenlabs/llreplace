<table border="0">
  <tr>
    <td>
      <!-- VERSION -->v6.12.10<br>
      <!-- DATE -->10-Dec-2026<br>
      macOS<br>
      <a href="https://landenlabs.com">Home</a>
    </td>
    <td>
      <a href="https://landenlabs.com">
        <img src="screens/landen_labs_300.webp" width="300" alt="LanDen Labs">
      </a>
    </td>
  </tr>
</table>

# llreplace
OSX / Linux / DOS  File find and replace text command line tool.

LLReplace searches file text data using regular expression and replaces matches with substitution text.

  [![Build status](https://github.com/landenlabs/llreplace/actions/workflows/build.yml/badge.svg)](https://github.com/landenlabs/llreplace/actions/workflows/build.yml)
  [![Known Vulnerabilities](https://snyk.io/test/github/landenlabs/llreplace/badge.svg)](https://snyk.io/test/github/landenlabs/llreplace)
  [![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](llcommon/LICENSE)
  ![Language](https://img.shields.io/badge/language-C%2B%2B17-blue.svg)
  ![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-lightgrey.svg)

### Dependencies
* [llcommon](https://github.com/landenlabs/llcommon) - shared LanDen Labs utility library (git submodule)

  
**Help screen**

<pre>


llreplace  Dennis Lang v6.12.10 (LandenLabs.com) Dec 10 2026

Des: Replace text in files
Use: llreplace [options] directories...

Main options:
   -from=&lt;regExpression>          ; Pattern to find
   -till&lt;regExpression>           ;   Optional end pattern to find
   -until&lt;regExpression>          ;   Optional end pattern to find
   -to=&lt;regExpression or string>  ; Optional replacment
   -backupDir=&lt;directory>         ; Optional Path to store backup copy before change
   -out= - | outfilepath          ; Optional alternate output, default is input file

   -includeItem=&lt;filePattern>     ; Include files or dir by regex match
   -excludeItem=&lt;filePattern>     ; Exclude files or dir by regex match
   -IncludePath=&lt;pathPattern>     ; Include path by regex match
   -ExcludePath=&lt;pathPattern>     ; Exclude path by regex match
   -range=beg,end                 ; Optional line range filter

   -regex                         ; Use regex pattern not DOS pattern
        The include/exclude patterns do an internal conversion to full regex
          *  -> .*     and ? -> .
        Ex: "*.png"   internally becomes  ".*.png"
        Use -regex before -inc/-exc options to force native regex pattern
     Example to ignore all dot directories and files:
          -regex -exclude="[.].*"

   directories...                 ; Directories or files  to scan

Other options:
   -ignoreCase                    ; Next pattern set to ignore case
   -force                         ; Allow updates on read-only files
   -no                            ; Dry run, show changes if replacing
   -inverse                       ; Invert Search, show files not matching
   -maxFileSize=&lt;#MB>             ; Max file size MB, def= 200
   -maxLineSize=320               ; Max line shown using -from only
   -binary                        ; Include binary files
   -quiet                         ; Do not show matches
   -line                          ; Force line-by-line compare, def: entire file
   -threads                       ; Search/Replace using multiple threads
   -threads=&lt;#threads>            ; Search/Replace using threads, capped at 10

PrintFmt:
   -printFmt=' %r/%f(%o) %l\n'    ; Printf format to present match
    Each special character can include minWidth.maxWidth
       %10s     = pad out to 10 wide minimum
       %10.10s  = pad out to 10 wide min and clip to max of 10
       Without min or max, use entire value

       %s = entire file path
       %p = just directory path
       %r = relative directory path
       %n = file name only (no extension)
       %e = extension
       %f = filename with extension
       %o = offset into file where match found
       %z = match length
       %m = matched string
       %l = matched line  (colorized output)
  ex: -%printFmt='%20.20f %08o\n'
  Filename padded to 20 characters, max 20, and offset 8 digits leading zeros.

NOTES:
   . (dot) does not match \r \n,  you need to use [\r\n] or  (.|\r|\n)*
   Use lookahead for negative condition with dot, ex: "(?!&lt;/section)."  Full patter below
   Use single quotes to wrap from and/or to patterns if they use special characters
   like $ dollar sign to prevent shell from interception it.

Examples
 Search only, show patterns and defaults showing file and match:
  llreplace -from='Copyright' '-include=*.java' -print='%r/%f\n' src1 src2
  llreplace -from='Copyright' '-include=*.java' -include='*.xml' -print='%s' -inverse src res
  llreplace '-from=if [(]MapConfigInfo.DEBUG[)] [{][\r\n ]*Log[.](d|e)([(][^)]*[)];)[\r\n ]*[}]'  '-include=*.java' -range=0,10 -range=20,-1 -printFmt='%f %03d: ' src1 src2
  llreplace -printFmt="%m\n" -from="&lt;section id='trail-stats'>((?!&lt;/section).|\r|\n)*&lt;/section>"

  output option can be used with search to save matches. Default is to console
  llreplace -out=matches.txt  -from=Copyright dir1 dir2 file1 file2

 Search and replace in-place:
  llreplace '-from=if [(]MapConfigInfo.DEBUG[)] [{][\r\n ]*Log[.](d|e)([(][^)]*[)];)[\r\n ]*[}]' '-to=MapConfigInfo.$1$2$3' '-include=*.java' src
  llreplace '-from=&lt;block>' -till='&lt;/block>' '-to=' '-include=*.xml' res
   llreplace -from="http:" -to="https:" -Exc='*/.git' .
   llreplace -from="http:" -to="https:" -Exc='*/.(git||vs)' .
   llreplace -from="http:" -to="https:" -regex -Exc='.*/[.](git||vs)' .
   llreplace -from="http:" -to="https:" -regex -exc="[.](git||vs)" .

  If input is dash, read from stdin, if @ read list of filepaths from stdin
    type foo.txt | llreplace -from="http:" -to="https:" -- - &gt;out.txt
    find . -name *.txt | llreplace -from="http:" -to="https:" @ &gt;out.txt

Regular expression language (ECMAScript / JavaScript-style):

  Anchors:
   ^                  ; Start of line (or string)
   $                  ; End of line (or string)
   \b  \B             ; Word boundary / not a word boundary

  Any char and repetition:
   .                  ; Any char except \r \n
   *                  ; 0 or more, greedy
   +                  ; 1 or more, greedy
   ?                  ; 0 or 1, greedy
   *?  +?  ??         ; Lazy (non-greedy) versions of above
   {n}                ; Exactly n times
   {n,}               ; n or more times
   {n,m}              ; Between n and m times

  Character classes:
   [abc]              ; Any one of a, b, c
   [^abc]             ; Any char except a, b, c
   [a-z0-9]           ; Range
   \d  \D             ; Digit / non-digit
   \w  \W             ; Word char [A-Za-z0-9_] / non-word char
   \s  \S             ; Whitespace / non-whitespace

  Groups and alternation:
   (...)              ; Capture group, $1 $2 ... in replacement
   (?:...)            ; Non-capturing group
   (?=...)            ; Positive lookahead
   (?!...)            ; Negative lookahead
   a|b                ; Alternation, match a or b

  Escaping:
   \.  \*  \+  \?  \(  \)  \[  \]  \{  \}  \|  \\
                      ; Backslash-escape to match the literal character
   [.] [*] [(] etc.   ; Alternative way to match a literal special char

  Replacement:
   $1 $2 ...          ; Backreference to capture group N in -to pattern
   $&amp;                 ; Entire match

  Note: since this is the same std::regex ECMAScript grammar on Mac, Linux
  and Windows, patterns are portable across platforms.

</pre>

### Install on Windows (signed release)

Download `llreplace-<version>-x64.zip` from the [release](https://github.com/landenlabs/llreplace/releases),
unblock it, extract it, and run `powershell -ExecutionPolicy Bypass -File .\install-msix.ps1`.
`llreplace.exe` and its MSIX package are signed with a self-signed `CN=LanDen Labs` certificate, which
the script trusts with one UAC prompt. The package puts the `llreplace` command on your PATH.
`uninstall-msix.ps1` removes it again. See [how-to-install.md](how-to-install.md);
`scripts\build-dist.ps1` builds the signed zip locally.

### Install on macOS

Download `llreplace-<version>-macos.pkg` from the [release](https://github.com/landenlabs/llreplace/releases)
and open it; it installs a universal `llreplace` in `/usr/local/bin`. A `.zip` with just the binary is
there too. See the macOS section of [how-to-install.md](how-to-install.md);
`scripts/build-dist-mac.sh` builds the pkg locally.

### License

```
Copyright 2026 Dennis Lang

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

 http://www.apache.org/licenses/LICENSE-2.0
Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
See [llcommon/LICENSE](llcommon/LICENSE) for the full license text.

Visit home website

[https://landenlabs.com](https://landenlabs.com)
