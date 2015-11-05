# PyPy Sandbox Installation

1. Get the PyPy repository:
   ```
   hg clone https://bitbucket.org/pypy/pypy
   ```
2. Install a current PyPy

   On Mac OS X: `brew install pypy`

3. Change into the pypy repo folder pypy/goal and build the sandboxed
   PyPy via
   ```
   ../../rpython/bin/rpython -O2 --sandbox targetpypystandalone.py
   ```
   This takes quite a while (22 minutes on my MacBook pro).

4. Run it:

   Currently this crashes, because the time module is used in the interactive shell.
   ```
$ cd ../sandbox/
$ ./pypy_interact.py ../goal/pypy-c 
'import site' failed
Python 2.7.10 (f48af5699c24, Nov 04 2015, 12:21:25)
[PyPy 4.0.1-alpha0 with GCC 4.2.1 Compatible Apple LLVM 7.0.0 (clang-700.1.76)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
Not Implemented: sandboxing for external function 'time'
Traceback (most recent call last):
  File "/bin/lib_pypy/_pypy_interact.py", line 20, in interactive_console
    text = "%s: ``%s''" % ( irc_header, some_topic())
  File "/bin/lib_pypy/_pypy_irc_topic.py", line 246, in some_topic
    import time
MemoryError
[Subprocess exit code: 1]
   ```

   Here is a temporary patch that circumvents the error, but does not solve the
   real problem. I sent it to pypy-dev and got the answer that the time module
   was and should be supported, but some clean-up of old code has broken the sandbox
   support.
   If I am allowed to, then I can fix the (probably easy) problem.
   Until then, you can use this work-around patch.
   ```
# HG changeset patch
# User Christian Tismer  <tismer@stackless.com>
# Date 1446672957 -3600
# Branch fix-sandbox
# Node ID f4296318c6bf2077c7535cdeebb001a3653aef4a
# Parent  f48af5699c242d420ade3a0389115c5697af3a03
fix the sandbox interactive shell

When the sandbox runs interactivelz, it complains and crashes because of the import
on the time module, which is unsupported in sandbox.

The patch circumvents this case by intercepting MemoryError.

diff --git a/lib_pypy/_pypy_interact.py b/lib_pypy/_pypy_interact.py
--- a/lib_pypy/_pypy_interact.py
+++ b/lib_pypy/_pypy_interact.py
@@ -25,6 +25,12 @@
             print(text)
         except ImportError:
             pass
+        except MemoryError:
+            if sys.pypy_translation_info['translation.sandbox']:
+                print("sandbox: _pypy_irc_topic has a forbidden import")
+                pass
+            else:
+                raise
     #
     try:
         if not os.isatty(sys.stdin.fileno()):
```
Further reading:

http://doc.pypy.org/en/latest/sandbox.html
