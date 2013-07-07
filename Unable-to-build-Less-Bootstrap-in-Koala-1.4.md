In koala 1.4, Less has been update to the version 1.4.0, and this breaks 1.3.1 code. Bootstrap also fails to compile under 1.4.0. [Prepare Bootstrap for LESS 1.4.0](https://github.com/twitter/bootstrap/issues/6037).

### How to fix this problem? 
1. Install Node.js, http://nodejs.org/download/

2. Open the terminal, install less 1.3.3: `npm install less@1.3.3 -g`

3. Koala settings > "General" > "Use System Libs", checke "less" option. For reference: [use custom compiler versions](https://github.com/oklai/koala/wiki#use-custom-compiler-versions).

4. Now, try to recompile Bootstrap again.