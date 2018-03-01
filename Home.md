http://www.math.sjsu.edu/~bremer/Teaching/Math163/LectureNotes/Lecture01.pdf
http://stat.wharton.upenn.edu/~pengyuan/stat430/notes/Lecturenotes2.pdf
http://opencourse.ncyu.edu.tw/ncyu/course/view.php?id=24

#### Prob1:  What is the probability that is a class of n students no two students have the same birthday?

Total number of days =365 (considering it as non leap year) 

The first person has the option to have any available day to be his birthday.
  So the probability for the first event (1st person has unique birthday)

![](https://github.com/maniBay6/prob/blob/master/prob1step1.gif)  
For the second event , provided the first person has a birth day, if it is to be different from the first person

![](https://github.com/maniBay6/prob/blob/master/prob1step2.gif)
                   
For a class of n students , it would be 


<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{365}{365}\times\frac{364}{365}\times\frac{363}{365}........\times\frac{(365-(n-1))}{365}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{365}{365}\times\frac{364}{365}\times\frac{363}{365}........\times\frac{(365-(n-1))}{365}" title="prob1ans" /></a>


#### Prob2:   In how many (distinguishable) ways can the letters in the word “PEPPER” be rearranged?

 There are 7 Characters in the word "PEPPER".

The number of combinations possible =
<a href="https://www.codecogs.com/eqnedit.php?latex=7\times6\times5\times4\times3\times2\times1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?7\times6\times5\times4\times3\times2\times1" title="prob2step1" /></a>

Since character P repeats 3 times.  it creates 3!(<a href="https://www.codecogs.com/eqnedit.php?latex=3\times2\times1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?3\times2\times1" title="prob2step2" /></a>) times duplicates

Similarly, for E ,it is 2! (<a href="https://www.codecogs.com/eqnedit.php?latex=2\times1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?2\times1" title="prob2step3" /></a>)times

So the unique combinations would be =<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{7\times6\times5\times4\times3\times2\times1}{(3\times2\times1)\times(2\times1)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{7\times6\times5\times4\times3\times2\times1}{(3\times2\times1)\times(2\times1)}" title="prob2step1" /></a> 
  
#### Prob 3 :  Consider a set of 12 antennas of which 4 are defective and 8 are functional.Assume that all the defective antennas and all the functional antennas are indistinguishable from each other. How many linear orderings are there in which no two defective antennas are consecutive?

******Let's call the functional antennas as "F" and defective as "D".******
        ******if there are 2 Fs and  2 Ds******
******then possible combinations  4!******
            ******F1F2D1D2******
            ******F1F2D2D1******
            ******F1D1F1D2******
            ******F1D1F2D2******
            ******F1D2F1D1******
            ******F1D2D1F2******
            ******...******
          ******So 4*3*2*1= 24******
******Removing the order******
           ******FFDD******
           ******FDFD******
           ******FDDF******
           ******DFFD ******
           ******DFDF******
           ******DDFF******
          
******Unique would be 6 ie 24/(2!2!).******
******So non consecutive D be******
          ******DFFD******
          ******DFDF******
          ******FDFD******
        ******Similarly if there are more Fs  say 3Fs******
 ******then******
          ******DFFFD******
          ******DFFDF******
          ******DFDFF******
          ******FDFFD******
          ******FDFDF******
          ******FFDFD******
         
******For our use case******
  
  ******4D's and 8F's******

  ******at pos1    DFDFDFDFs******
     ******2  FDFDFDFDF..******
     ******3  FFDFDFDFDF..******
    ******upto 8 ******
   
   ******DFFDFDFDF...******
   ******DFDFFDFDF   ******

ans
Suppose there are a total of 7 antennas, 2 of which are bad. That means n=7, m=2, so the number of good antennas is n−m=5. We line up the five good ones, and ask where the bad ones can go:

__ G __ G __ G __ G __ G __

Each of the places where there's a line is an available spot for one (and no more than one!) bad antenna. Do you see how there are six available spots? That's n−m+1.

<a href="https://www.codecogs.com/eqnedit.php?latex=\binom{n-m+1}{m}{(3\times2\times1)\times(2\times1)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\binom{n-m+1}{m}" title="prob3step1" /></a> 
      
         
      