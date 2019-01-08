Są dwa podejścia do tzw. [szyfru Cezara](https://pl.wikipedia.org/wiki/Szyfr_Cezara):

Jedno to dość problematyczna i męcząca zabawa ifami, jak u Sławka:
```c
#include<stdio.h>
#include<stdlib.h>

void szyfr(char[]);

int main()
{
    szyfr("Zosia");
}

void szyfr(char napis[])
{
    int i=0;

    while(napis[i]!='\0')
    {
        if((napis[i]>='a'&&napis[i]<'z')||(napis[i]>='A'&&napis[i]<'Z'))
            printf("%c",napis[i]+1);
        if(napis[i]=='z')
        {
            napis[i]='a';
            printf("%c",napis[i]-25);
        }
        if(napis[i]=='Z')
        {
            printf("%c",napis[i]-25);
        }
        i++;
    }
}
```
Aczkolwiek, można to rozwiązać korzystając z pewnych przyjemnych własności:
```c
// za https://4programmers.net/Forum/C_i_C++/245547-szyfr_cezara_w_jezyku_c 
#include <ctype.h>
#include <stdio.h>
 
int main(void)
  {
   int ch,key;
   printf("Podaj przesuniecie: "); // nawet ujemne ujdzie do odszyfrowania
   scanf("%d",&key);
   key%=26;
   if(key<0) key+=26;
   printf("Podaj wiadomosc (<Ctrl-Z>-koniec):");
   while((ch=getchar())!=EOF)
     {
      if(isupper(ch)) putchar('A'+(ch-'A'+key)%26); //najciekawsze linijki
      else if(islower(ch)) putchar('a'+(ch-'a'+key)%26);
      else putchar(ch);
     }
   return 0;
  }
```
Przy przesunięciu o jeden rzeczywiście możemy po prostu obsłużyć przypadek graniczny, ale dla np. Cezara(por. link wyżej) to byłoby już nudne - trikiem jest odjęcie 'a'(wtedy dla angielskiego alfabetu mamy liczby 0-25 będące reprezentacją kolejności znaków), dodanie przesunięcia i modulo o liczbę znaków(26), potem dodaniem z powrotem 'a' abyśmy otrzymali tzw. znak drukowalny(wyświetlenie 10 nie dałoby 10 litery alfabetu tylko bodajże spacji). 