## I LOVE LSB -1 :-


In the description :- How would you express love in a 1100?

the code word for “I LOVE YOU” in nokia 1100 is  143, 

Selecting the R G B values to 1 4 3 using any steg tools will reveal the flag.

Flag :-

```
ts_cyber{custom_  bits_are  _fun}
```


## I LOVE LSB -2 :-

In the description :- In the depths of an image, The sum of always and forever makes love heard,  1100
Now again follow the same steps as mentioned in I LOVE LSB -1, 
Now you will get a CeaserCiphered link, 

Push that to 16 times (6+3+7, {637 code word for Always and Forever in 1100}), you get a link to a reddit post and there a git repo will be given, 

The last pushed file (log.txt) contains the flag


Flag :-

```
ts_cyber{VG3w5464dhjadggh$CMyBJjO0zflAV$q}
```

## RRR :-

The flag is hidden in the LSBs of the red channel.

1. Read the image and access the pixel values.
2. For each pixel, extract the LSB of the red channel.
3. Reconstruct the flag by converting the binary string into ASCII characters.
4. End the extraction when they encounter the null byte ('\x00'), which indicates the end of the embedded flag.

Flag :-

```
ts_cyber{pictures_can_actually_be_really_complicated_huh?}

```