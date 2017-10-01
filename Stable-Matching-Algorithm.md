
## Files

+ frmstablematching.ui
+ ui_frmstablematching.h
+ frmstablematching.h
+ frmstablematching.cpp

## Description

This algorithm use Arrays and List, according whith the book. In this case i prefered used a Stack Structure instead of a List Structure to implement the algorithm, but it still keep the *O(1)* execution time.

```

Build  preferences model, using the grids for women and men

At the begin all women and men are free

While there is man *m* who is free and hasn´t proposed every woman.

  Choose such a man m
  Let w be the highest-ranked woman in m's preference list to whom m has not yet proposed

  If w is free then
    (m,w) become engaged
  Else w is currently engaged to m´
    If w prefere m´ to m then
      m remain free
    Else
      (m,w) become engaged
      m´ become free
    End If
  End If
End While

Return the set S of engaged pairs
```

To use it you must:
  1. set the amount of pairs, men-women to build a model with pre-data.
  2. Set the preference of each woman and man, using the grids that are available in the form. **Be careful to not repeat a man o woman in each preference list.**
  3. Once the preference lists are filled press the button *Run Algorithm*. The final match will appear into the left table.

![](https://github.com/jorgemedra/Algorithms/blob/master/docs/imgs/stablematch.png)

The code for the algorithm is:

```c++
int* frmStableMatching::stableMatching(int size, int** manPref, int** womanPref, stringstream& steps)
{
    steps << "-------------- Begin Stable Matching Algorithm--------------" << endl;

    int stepCount = 0;
    int* womanEngagement = new int[size];
    int* nextOffer = new int[size];
    stack<int> singleMen;

    //Create the Stack of single men and initialize the auxiliary arrays.
    for(int i=size-1; i>=0; i--)
    {
        singleMen.push(i);
        nextOffer[i] = 0;
        womanEngagement[i] = -1;
     }

    while(singleMen.size() > 0) //While there is a single man.
    {
        int m = singleMen.top();            //O(1): Get the inmediaty free man.
        int wp = manPref[m][nextOffer[m]];  //O(1): Chose the next woman to offer.
        int cm = womanEngagement[wp];            //O(1): Get the Current Man in her list of preference of current woman.

        stepCount++;
        steps << "Step: (" << stepCount << ")" << endl;
        steps << "\tMan["<< (m + 1) << "] Offer to Woman [" << (wp + 1) << "] who is his Preference order list: " << (nextOffer[m] + 1) << endl;

        singleMen.pop(); //take out the first man of stak cause he is offering.
        nextOffer[m]++;

        //Evaluate the preferences of her for both candidates.
        int Poffer = womanPref[wp][m];
        int Pcurrent = -1;

        if(cm >=0)
            Pcurrent = womanPref[wp][cm];

        steps << "\tPreference Offer: [" << (Poffer+1) << "] VS Current Preference [" << (Pcurrent+1) << "]" << endl;

        if(Pcurrent == -1 || cm ==-1 || (Poffer < Pcurrent)) //If the woman has no engagement or the offer is greate than current (from 1 to n the prefreence)
        {
            if(cm > -1)
            {
                singleMen.push(cm); //The previous engagement Man is become free of engagement.
                steps << "\tWoman [" << (wp+1) << "] end engagement with man [" << (cm+1) << "] and become free" << endl;
            }
            womanEngagement[wp] = m; //Set the new engagement.
            steps << "\tWoman [" << (wp+1) << "] now is engagement with man [" << (m+1) << "]" << endl;
        }
        else
        {
            singleMen.push(m); //The Man who offers become free again.
            steps << "\tWoman [" << (wp+1) << "] denied offer of man [" << (m+1) << "]" << endl;
        }
    }

    delete[] nextOffer;

    steps << "--------------- End Stable Matching Algorithm ---------------" << endl;
    return womanEngagement;
}
```



# References

+ [Algorithm Design,  by Jon Kleinberg](https://www.amazon.com.mx/Algorithm-Design-Jon-Kleinberg/dp/0321295358)