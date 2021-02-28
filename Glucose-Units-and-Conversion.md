## Information
Blood glucose is a measure of how much glucose is in your blood. This is typically measured in mg/dL (milligrams per deciliter) and mmol/L (millimoles per liter). The units you use for glucose measurements will vary depending on which country you live in.

## Conversions
Converting between mg/dL and mmol/L can be done by dividing or multiplying by a factor of `18`.

* To convert mg/dL -> mmol/L: divide the reading by `18`
* To convert mmol/L -> mg/dL: multiply the reading by `18`

<details>
<summary>Chart</summary>

mg/dL -> mmol/L | mmol/L -> mg/dL
:----: | :----:
40 ~ 2.2 | 2.0 ~ 36
45 ~ 2.5 | 2.5 ~ 45
50 ~ 2.8 | 3.0 ~ 54
55 ~ 3.1 | 3.5 ~ 63
60 ~ 3.3 | 4.0 ~ 72
65 ~ 3.6 | 4.5 ~ 81
70 ~ 3.9 | 5.0 ~ 90
75 ~ 4.2 | 5.5 ~ 99
80 ~ 4.4 | 6.0 ~ 108
85 ~ 4.7 | 6.5 ~ 117
90 ~ 5.0 | 7.0 ~ 126
95 ~ 5.3 | 7.5 ~ 135
100 ~ 5.6 | 8.0 ~ 144
110 ~ 6.2 | 8.5 ~ 153
120 ~ 6.7 | 9.0 ~ 162
130 ~ 7.2 | 9.5 ~ 171
140 ~ 7.8 | 10.0 ~ 180
150 ~ 8.3 | 10.5 ~ 189
160 ~ 8.9 | 11.0 ~ 198
170 ~ 9.4 | 11.5 ~ 207
180 ~ 10.0 | 12.0 ~ 216
190 ~ 10.6 | 12.5 ~ 225
200 ~ 11.1 | 13.0 ~ 234
220 ~ 12.2 | 13.5 ~ 243
240 ~ 13.3 | 14.0 ~ 252
260 ~ 14.4 | 14.5 ~ 261
280 ~ 15.5 | 15.0 ~ 270
300 ~ 16.7 | 16.0 ~ 288
320 ~ 17.8 | 17.0 ~ 306
340 ~ 18.9 | 18.0 ~ 324
360 ~ 20.0 | 19.0 ~ 342
380 ~ 21.1 | 20.0 ~ 360
400 ~ 22.2 | 21.0 ~ 378
420 ~ 23.3 | 22.0 ~ 396
440 ~ 24.4 | 23.0 ~ 414
460 ~ 25.5 | 24.0 ~ 432
</details>

## Measurement units per country
A chart of blood glucose measurement units used per country can be found below. Please note that the information on this chart may be out of date or inaccurate for some countries. *Do not rely on this chart for any medical decisions, it is only intended to give a better understanding of where certain measurement units may be used.*

<details>
<summary>Chart</summary>

|Country|Glucose Measurement Unit(s)|
|---|---|
|Algeria|mg/dL|
|Argentina|mg/dL|
|Australia|mmol/L|
|Austria|mg/dL|
|Bahrain|mg/dL|
|Bangladesh|mg/dL|
|Belgium|mg/dL|
|Brazil|mg/dL|
|Canada|mmol/L|
|Caribbean Countries|mg/dL|
|Chile|mg/dL|
|China|mmol/L|
|Columbia|mg/dL|
|Czech Republic|mmol/L|
|Denmark|mmol/L|
|Ecuador|mg/dL|
|Egypt|mg/dL|
|Finland|mmol/L|
|France|mg/dL|
|Georgia|mg/dL|
|Germany|mg/dL, mmol/L|
|Greece|mg/dL|
|Hong Kong|mmol/L|
|India|mg/dL|
|Indonesia|mg/dL|
|Ireland|mmol/L|
|Israel|mg/dL|
|Italy|mg/dL|
|Japan|mg/dL|
|Jordan|mg/dL|
|Kazakhstan|mmol/L|
|Korea|mg/dL|
|Kuwait|mg/dL|
|Lebanon|mg/dL|
|Luxembourg|mg/dL|
|Malaysia|mmol/L|
|Malta|mmol/L|
|Mexico|mg/dL|
|Netherlands|mmol/L|
|New Zealand|mmol/L|
|Norway|mmol/L|
|Oman|mg/dL|
|Peru|mg/dL|
|Philippines|mg/dL|
|Poland|mg/dL|
|Portugal|mg/dL|
|Qatar|mg/dL|
|Russia|mmol/L|
|Saudi Arabia|mg/dL|
|Singapore|mmol/L|
|Slovakia|mmol/L|
|Slovenia|mmol/L|
|South Africa|mmol/L|
|Spain|mg/dL|
|Sub-Saharan Africa|mg/dL, mmol/L|
|Sweden|mmol/L|
|Switzerland|mmol/L|
|Syria|mg/dL|
|Taiwan|mg/dL|
|Thailand|mg/dL|
|Tunisia|mg/dL|
|Turkey|mg/dL|
|Ukraine|mmol/L|
|United Arab Emirates (UAE)|mg/dL|
|United Kingdom|mmol/L|
|United States|mg/dL|
|Uruguay|mg/dL|
|Venezuela|mg/dL|
|Vietnam|mmol/L|
|Yemen|mg/dL|

<cite>from [Diabetes FAQs - Blood Glucose Measurement Units - Abbott Diabetes Care](https://web.archive.org/web/20110706100159/http://www.abbottdiabetescare.com.au/diabetes-faq-measure-units.php)</cite>
</details>

## Exact Conversions
*This section is not important information to everyone, it is only here for those who are curious.*

The conversion factor of `18` given in the [conversions section above](#conversions) is not as precise as it can be. This preciseness was traded for ease of understanding as it's not necessary for the average person to use the exact conversion factor in everyday glucose conversions.

### Why don't we use the precise conversion factor for most calculations?
The percentage difference between the simplified factor (`18`) and the exact/precise factor (`18.0156`) is `0.0866291%`, which is an extremely negligible loss in precision. In most cases, someone who needs to convert a blood glucose value will not be dealing with such a large value that the precision loss with the simplified factor won't be critical. As the blood glucose value you're converting from increases, the difference between the simplified and precise factors increases linearly. You can use [this Desmos calculator](https://www.desmos.com/calculator/7ct6n1ufwq) to see for yourself. It's difficult to see the actual difference on your screen, but if you click and drag on the line you can see the Y value (difference between the two conversion factors) increasing slowly with the X value (blood glucose in mg/dL).

### What reasons would facilitate a need for the precise conversion factor?
The main reason for using the precise conversion factor would be in calculators. As stated in the previous answer, most people will not be dealing with large glucose values that results in a noticeable drift between the simplified and precise factors (as the value gets larger, so does the difference between the simplified and exact factors), but calculators may encounter these large values that can make a noticeable difference in the resulting value. In addition, the calculator may need to perform further calculations using the result (for example, estimating the [HbA1c](A1c)) which means having the result as precise as possible will help ensure calculations are as accurate as they can be.

### Explanation

#### SI Prefixes
I would recommend looking at the following SI prefixes if you aren't familiar with them already, as they are used extensively throughout this explanation. I try my best to keep the explanation simple, but it might be handy to refer back to this chart throughout the reading:

Prefix  | Decimal Factor | Power Factor
--------|----------------|-------------
NOTHING-| 1              | 10^0
deci-   | 0.1            | 10^-1
milli-  | 0.001          | 10^-3

#### What are moles?
Put simply: [a mole](https://en.wikipedia.org/wiki/Mole_(unit)) is a fixed number of particles. What that number is and the history of the mole is beyond the scope of this explanation, but just think of a mole similarly to how the word 'dozen' represents a number. "I have a dozen eggs", and "I have one mole of hydrogen" are similar: they're saying you have X number of Y thing. This fixed number is not arbitrary, it was chosen to allow us to convert between atomic mass (explained in the next section) and molar mass (measured in moles) with relative ease.

#### What is glucose?
Glucose is a molecule. Molecules are made up of two or more atoms. Glucose has a molecular formula of C6H12O6, which means that it is made up of the following:
* 6 carbon atoms
* 12 hydrogen atoms
* 6 oxygen atoms

If we look at a [periodic table](https://ptable.com/), you will see a number at the bottom of each element's box. This is an [atomic mass](https://en.wikipedia.org/wiki/Atomic_mass). The atomic mass is usually measured in [daltons](https://en.wikipedia.org/wiki/Dalton_(unit)) (symbolised with `u`). 

If we calculate the total weight, we get `(12.011 × 6) + (1.008 × 12) + (15.999 × 6) = 180.156u`. The mole was defined so that 1 dalton is (for most cases) equal to grams per mole, so we can redefine the value of `180.156 daltons` to `180.156 grams/mole`.

The total weight of glucose is therefore `180.156 grams/mole`. That may have been confusing, but what you need to take away is the total weight we calculated means that `180.156` grams of a glucose molecule is equal to 1 mole, allowing us to convert between grams (weight) and moles (fixed number of particles).

#### How do we actually convert?
I will be converting from mg/dL. The mg/dL measurement can be converted directly from milli-grams of glucose to milli-moles of glucose because mmol/L uses the same SI prefix and we know that converting grams to and from moles has a linear relationship (thanks to our grams/mole value found earlier), therefore no conversion is necessary at this step.

The last remaining difference between mg/dL and mmol/L is the volume measurement (liter/litre):

mg/dL uses deci-liters which means that `1 mg/dL = 0.1 mg/L`.

You can convert from deci-liters to liters by multiplying the mg/dL value by the power factor for 'deci-' in
the chart above:<br>
`1 mg/dL = (1 × 10^-1) mg/L = 0.1 mg/L`

You can do the opposite and convert from liters to deci-liters by dividing instead of multiplying:<br>
`0.1 mg/L = (0.1 ÷ 10^-1) mg/dL = 1 mg/dL`

Now that we know how to convert the liters into deciliters and vice-versa, we can apply it to mg/dL and mmol/L.
Remember, we don't need to convert 'mg' and 'mmol' since they're using the same base prefix.

For now, I'm going to do two things to help make it easier to see what's happening:
- I'll use a larger value to convert from
- I will substitute our gram <-> mole conversion factor with `C` (for 'conversion factor')

`99 mg/dL = (99 ÷ 10^-1) ÷ C mmol/L`

This looks confusing, but let me break it down. I'll start with the parenthesis first:<br>
`(99 ÷ 10^-1)`

We need to convert from deci-liters to liters, so we are dividing by the deci- conversion factor.
This effectively gives the value in mg/L, which is `990` mg/L.

The next step is to convert from (milli)grams to (milli)moles, which is what `C` is for. Remember that `C` is measured in `C` grams per mole, so if we have grams and we want to get how many moles makes up our number of grams, we use division:<br>
`990 ÷ C`

`C`'s exact value (explained at the start of this comment) is `180.156`, so replacing `C` with that makes the equation:<br>
`990 ÷ 180.156`

And with that, my calculator gives me approximately `5.49` as the result. We measure mmol/L for blood glucose with
one decimal place, so rounding the result gives us `5.5` mmol/L as the final result. Confirming this with an
online calculator for blood glucose confirms our answer, which means we have successfully converted glucose units!

And to make a equation for our process, we can plug in the value of `C` (it was only there to reduce the amount
of numbers in the equation at first glance) and replace our mg/dL value with a variable, such as `G`:<br>
`G mg/dL = (G ÷ 10^-1) ÷ 180.156 mmol/L`

#### Simplifying

We're not done though. As nice as it seems, we're having to do quite a bit of work to convert measurement units.
We can simplify the equation by combining the division steps into one.

To do this, multiply the `10^-1` and `180.156` together. The result of this is `18.0156`, which may look familiar.
This becomes our new value to divide by when converting from mg/dL to mmol/L.

For converting from mmol/L to mg/dL, we just need to switch from division to multiplication. Again, our
conversion factor of `180.156` is how many grams makes up one mole, so if we want to get how many grams is in a
number of moles, we multiply by that grams/mole factor instead of dividing by it.

Finally, we come to the final equation:<br>
`G mg/dL = G ÷ 18.0156 mmol/L`

And lastly, for mmol/L to mg/dL (with `M` representing our mmol/L value):<br>
`M mmol/L = M × 18.0156 mg/dL`
