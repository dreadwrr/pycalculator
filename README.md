# pycalculator
last updated: 12/04/2026 <br>
added DMS and <->DEG to top <br><br>
This calculator is from my main application and will be updated when bugs are discovered <br>
- Format adjusted for both linux and windows
- Added support for up to 150 decimal precision. The calculator works 30 decimals above this.
- Added saved history
- Finished debug mode
- Added helper functions for changing theme, decimal precision and getting current history

scientific calculator <br>

two modes regular and scientific. regular mode uses floats which are 14 to 15 decimals. scientific uses mpmath for arbitrary precision if installed which can also use gmpy2 package. to work at 70 decimal precision or above  <br>

alternative block theme <br>
has exponent threshold <br>
expression history view and logging <br><br>

```python
if self.calculator is None:
  self.calculator = SCalculator(appdata_local="", mode="scientific", sci_threshold=6, decimals=51, theme="block", history_view=False,
                                saved_history="", rand_max=1000000, rand_min=0, logger=print, log_level="ERROR", parent=None)
```
![Alt text](https://i.imgur.com/jGhKhsg.png)  ![Alt text](https://i.imgur.com/nD1HNnL.png) <br><br>

# change history
12/04/2026 <br>
added function buttons DMS and <->DEG where other buttons can be added for different math functions <br>
10/24/2026 <br>
Added divide, multiply, subtract, add and equals icons for proper positioning as text was misaligned. <br>
10/22/2026 <br>
Added convention recursion for logbase root and rndg. Added preview_log list to tokenize expression which can used for a custom parser
without going through eval. Added other bug fixes. <br>
09/24/2026 <br>
when a result is truncated to fit the display the full precision is stored if working off the answer. <br>
09/12/2026 <br>
fixed when after pressing operator the . button works properly. It wouldnt after pressing an operator button. <br>
08/16/2026 <br>
fixed bug with negate button ln 894 <br>
07/08/2026 <br>
added on right click rnd rndint and rndg for gaussian. these are alt functions like probability ect to keeps the ui cleaner <br>
07/04/2026 <br>
added paste input and window popup on invalid number <br><br>

sourced from CodeQuestions <br>
https://github.com/CodeQuestions/PyQt5-Video-Book <br>
https://forum.porteus.org/go.php?https://www.youtube.com/watch?v=2XdhmcyAnH0&t=65s <br><br>
see also my pyside [alarm clock](https://github.com/dreadwrr/pyqtalarm)
