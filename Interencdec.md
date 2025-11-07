#Description
Can you get the real meaning from this file.(A file was attached)

#Solution
The initial file contained a long string that was clearly Base64 encoded identifiable by the character set and the == padding.I decoded this first layer using the base64 -d command. The ouput again seemed to be encoded by base64 due to "==" padding and I decoded it to get an arbitarary string. I went to hint which gave me an idea this problem had multiple layers of encoding done and the most basic ROT came in my mind but I wasnn't sure of the argument for which a little survey on google got introduced me to ceaser command which I downloaded and successfully decoded to retrieve the flag.

```Bash	

ritesh@LAPTOP-9AUNFI81:~$ cat 'enc_flag (2)' | base64 -d
b'd3BqdkpBTXtqaGx6aHlfazNqeTl3YTNrX2g0N2o2azY5fQ=='
ritesh@LAPTOP-9AUNFI81:~$ echo "d3BqdkpBTXtqaGx6aHlfazNqeTl3YTNrX2g0N2o2azY5fQ==" | base64 -d
wpjvJAM{jhlzhy_k3jy9wa3k_h47j6k69}
ritesh@LAPTOP-9AUNFI81:~$ sudo apt install bsdgames
...
Setting up bsdgames (2.17-33) ...
ritesh@LAPTOP-9AUNFI81:~$ echo "wpjvJAM{jhlzhy_k3jy9wa3k_h47j6k69}" | caesar
picoCTF{caesar_d3cr9pt3d_a47c6d69}
```

#Flag

picoCTF{caesar_d3cr9pt3d_a47c6d69}

#Learnings
I learnt how to tackcle multiple layers of encoding and also the use of ceaser command
