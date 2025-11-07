#Challenge Description

Cryptography can be easy, do you know what ROT13 is? cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_GYpXOHqX}

#Solution

The challenge description provides the important clue.The text "do you know what ROT13 is?" explicitly names the cipher.I researched a bit about it and came to know it changes letters with 13 spaces leaving symbols like _, {, and } unchanged.

To solve this, I decided to write a simple Java program to automate the decryption.

```
public class Rot13 
{
     public static String rot13(String input) 
     {
        StringBuilder sb = new StringBuilder();
        for (char c : input.toCharArray()) {
            if (c >= 'a' && c <= 'z') {
                
                if (c > 'm') {
                    
                    c -= 13;
                } else {
                
                    c += 13;
                }
            } else if (c >= 'A' && c <= 'Z') {
                
                if (c > 'M') {
                    
                    c -= 13;
                } else {
                    
                    c += 13;
                }
            }
            sb.append(c);
        }

        return sb.toString();
    }

    public static void main(String[] args) {
        
        String cipherText = "cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_GYpXOHqX}";

        
        String plainText = rot13(cipherText);

        
        System.out.println("Ciphertext: " + cipherText);
        
        System.out.println("Plaintext:  " + plainText);
    }
}

```
I passed the provided ciphertext into my program:

cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_GYpXOHqX}

The program executed and produced the following output:

picoCTF{next_time_I'll_try_2_rounds_of_rot13_TLcKBUdK}

This revealed the flag.

#Flag
picoCTF{next_time_I'll_try_2_rounds_of_rot13_TLcKBUdK}

#Learnings
Learnt what a ROT13 cipher does.
