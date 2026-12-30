# DiceValidator

A console app that helps you check whether a die is fair. Roll it, enter the results, and compare how often each side came up with what a perfectly balanced die would give.

## Run it

Requires the [.NET SDK](https://dotnet.microsoft.com/download) and the .NET 6 runtime.

```bash
dotnet run --project DiceValidator
```

Enter the number of sides, how many rolls you'll make (default 100), then each result. Press Enter on an empty line to stop early.

## Example

Five rolls of a six-sided die:

```text
Mean: 3.000
Median: 3
Mode: 3

Standard Probability of rolling any one value on this die: 0.16666666666666666
Probability of rolling (from sample):
1:	0.2000
2:	0.2000
3:	0.4000
4:	0.0000
5:	0.0000
6:	0.2000
```

More rolls give a more reliable picture; five is far too few to judge a die.
