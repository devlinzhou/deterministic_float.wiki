Welcome to the deterministic_float wiki!


### IEEE-754 float & My GFloat
* IEEE-754 float
  <table  >
    <tr>
        <th align="center" >sign</th>
        <th align="center" colspan = "5" width="400">exponents（8 bits）</th>
        <th align="center" colspan = "5" width="400">fractions（23 bits）</th>
    </tr>
    <tr>
        <td >31</td>
        <td >30</td><td>29</td><td>...</td><td>24</td><td>23</td>
        <td >22</td><td>21</td><td>...</td><td>1</td><td>0</td>
    </tr>
    </table>

    * $\mathbf{X}_{IEEE754} = (-1)^\mathbf{sign} \times (1.\mathbf{fraction}) \times 2 ^{\mathbf{exponent} - 127}$
* GFloat
  <table  >
    <tr>
        <th align="center" >sign</th>
        <th align="center" colspan = "5" width="400">fractions（23 bits）</th>
        <th align="center" colspan = "5" width="400">exponents（8 bits）</th>
    </tr>
    <tr>
        <td >31</td>
        <td >30</td><td>29</td><td>...</td><td>9</td><td>8</td>
        <td >7</td><td>6</td><td>...</td><td>1</td><td>0</td>
    </tr>
    </table>
    
    * $\mathbf{X}_{GFloat} = (-1)^\mathbf{sign} \times (\mathbf{fraction}) \times 2 ^{\mathbf{exponent} - 127}$


### Transcendental function
 * Sin、Cos : Mathematica MiniMaxApproximation or use look-up table
    * https://reference.wolfram.com/language/FunctionApproximations/tutorial/FunctionApproximations.html
 * ASin、ACos、Atan : Taylor expansion
    * https://www.wolframalpha.com/input?i=taylor+series+of++asin%28x%29+
 * InvSqrt、Sqrt : Mathematica MiniMaxApproximation + Newton's method
 * Exp、Pow : convert to power of 2 to calculate
 * Log、Log10 : convert to logarithm of 2 to calculate
 * pow2、log2 ：scanforwardbits to get exponent of the number. and use MiniMaxApproximation to caculate [0.5~1.5] value

### BenchMark
 * random input
