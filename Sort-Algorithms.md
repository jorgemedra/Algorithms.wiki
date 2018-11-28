This section shows how were implemented the next sort algorithms:

+ Gnome (*O(n^2)*)
+ Insertion (*O(n^2)*)
+ Selection (*O(n^2)*)
+ Buble (*O(n^2)*)
+ Merge (*O(n log(n))*)
+ Quick (*O(n log(n))*)

# Files

+ sortalgorithms.h
+ frmsort.h
+ frmsort.cpp
+ frmsorts.ui

# Description

+ Each class and method are contained under the `namespace sort`.
+ The file `sortalgorithms.h` provides several templates to implement each of the algorithms which are previously mentioned and trying to consider several data type which can be sorted.
+ In the case the `Merge`and `QuickSort`, the algorithm use two threads to divide the work.

# Using Sort Algorithms

To invoke a Sort Algorithm it's necessary to invoke the function:

`void sort::Sort(size_t size, Item begin, Item end, Algorithm algSort, std::stringstream& steps)`

This function requires the next arguments:
   
+ `size_t size`: The amount of items that will be sorted. 
+ `Item begin`: An `std::vector<T>::iterator` which has the begin of the vector.
+ `Item end`: An `std::vector<T>::iterator` which has the end of the vector.
+ `sort::Algorithm algSort`: Reference to one of these available algorithms: *Gnome Sort*, *Insetion Sort*, *Selection Sort*, *Buble Sort*, *Merge Sort* and `Quick Sort`.
+ std::stringstream& steps. Reference to a `stringstream` that will be used to store the execution log.

So, the basic sample to sort some `vector` requires to create an instance of the Algorithm which shall be used and send it through the `Sort` function  with its remain arguments:

```c++
stringstream out;
vector<int> serie{3,6,8,2,83,91};
sort::Gnome<int> sortAlg;

size_t size = serie.size();
sort::Sort(size, serie.begin(), serie.end(), sortAlg, out);

out << "\tSorted Output:" << endl << "\t[";
for(int x:serie)
  out << x << " ";
out <<"]" << endl << endl;
```

The next sample shows how to use all the algorithms:

```c++
void frmSort::on_cmdRun_clicked()
{
    stringstream out;
    vector<int> serie{};

    parseInput(serie);

    if(serie.size() <= 0)
    {
        writeLog("There is no a valid input to sort.\n");
        return;
    }

    int index = ui->cmbAlgorithm->currentIndex();
    index = index<0? 0:index;

    int code = ui->cmbAlgorithm->itemData(index).toInt();
    QString name = ui->cmbAlgorithm->itemText(index);

    out << "Executing Sort Algorithm: " << name.toStdString() << "[" << code << "]" << endl;
    writeLog(out.str());
    out.str("");

    size_t size = serie.size();


    if(code == Sort::ALG_CODE::Gnome) //Gnome Sort
    {
        sort::Gnome<int> sortAlg;
        sort::Sort(size, serie.begin(), serie.end(), sortAlg, out);
    }
    else if(code == Sort::ALG_CODE::Insertion) //Intertion Sort
    {
        sort::Insertion<int> sortAlg;
        sort::Sort(size, serie.begin(), serie.end(), sortAlg, out);
    }
    else if(code == Sort::ALG_CODE::Selection) //Selection Sort
    {
        sort::Selection<int> sortAlg;
        sort::Sort(size, serie.begin(), serie.end(), sortAlg, out);
    }
    else if(code == Sort::ALG_CODE::Buble) //Buble Sort
    {
        sort::Bubble<int> sortAlg;
        sort::Sort(size, serie.begin(), serie.end(), sortAlg, out);
    }
    else if(code == Sort::ALG_CODE::Merge) //MERGE Sort
    {
        sort::Merge<int> sortAlg;
        sort::Sort(size, serie.begin(), serie.end(), sortAlg, out);
    }
    else if(code == Sort::ALG_CODE::Quick) //Quick Sort
    {
        sort::Quick<int> sortAlg;
        sort::Sort(size, serie.begin(), serie.end(), sortAlg, out);
    }

    out << "\tSorted Output:" << endl << "\t[";

    for(int x:serie)
       out << x << " ";
    out <<"]" << endl << endl;

    writeLog(out.str());
}
```
> The last sample use the data that `frmsort` provides.
