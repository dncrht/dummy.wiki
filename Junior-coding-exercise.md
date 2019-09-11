# Prerequisites
Set up the application following the instructions on the [README](https://github.com/dncrht/dummy/blob/master/README.md) file.
Have the application running in your machine and accepting browser requests. Visit http://localhost:3005/
You'll be able to see something like this:



# Motivation
Sometimes our users have non-ASCII characters on their names. Eg:

```
Wacław Kiełtyka
Andrés Cigüeña
Cristòfol Calçot
Ząbek Oloś
```

We often generate reports that include users names. Those reports are fed into third party tools, but they break when one of these nonstandard characters appear.
Therefore, we have decided not to store any non-ASCII character in the database when the user signs up.

# Your task
We want you to modify the application so we don't store non-ASCII characters when creating new users. For the example names given above, that'd mean they'll be stored as:

```
Waclaw Kieltyka
Andres Ciguena
Cristofol Calcot
Zabek Olos
```

It'll be better if you come up with a list of character substitutions that not only covers the example cases but a wider spectrum.

Once this change is done, when signing up as this user, he'll see this message:

## Bonus question
How would you proceed if we wanted to show the name correctly spelled to the user, but without non-ASCII characters when we generate reports?
