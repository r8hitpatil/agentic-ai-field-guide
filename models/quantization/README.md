# What is Quantization?

> Shrinking a model by **storing its numbers with less detail**.

## In simple words

- It is like saving a photo at lower quality: a much smaller file that looks nearly the same.
- Models hold billions of numbers called weights.
- Rounding them saves memory and can make the model faster.

## Everyday situations

**Running AI on a laptop**
- A 7-billion-weight model needs about 14 GB at 16 bits per number.
- At 4 bits it needs about 4 GB, so it fits.

**Lower server bills**
- A company shrinks its model.
- Each machine can then serve more people.

## How it works

1. Take a trained model.
2. Round its numbers to fewer bits, such as from 16 to 8 or 4.
3. Test it to see how much quality was lost.

## Where it goes wrong

- Too much rounding makes answers noticeably worse.
- Small models often suffer more than large ones.

## Remember

- 8-bit is usually a small loss. 4-bit saves more but needs testing.
- It shrinks the same model. Distillation trains a new, smaller one.
