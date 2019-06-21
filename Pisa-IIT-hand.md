## Getting the code:
get the iit modified package:
```
git clone git@github.com:SIRSIIT/qb_interface_node.git
catkin build 
```

## Getting old qb tools
```
git clone git@github.com:SIRSIIT/qbadmin.git
git clone git@github.com:SIRSIIT/qbAPI.git

cd qbAPI/src
make
cd ../..
cd qbadmin/src
make
cd ../bin_unix/
./qbadmin -p
```
- ensure it's in Control Mode: Current 
- remember hand ID
- zero it: ```  ./qbadmin 1 -z ```

## Running the hand:
Check [here](https://github.com/SIRSIIT/qb_interface_node)

## Zeroing the hand
From time to time, if the hand starts acting strange, you might need to reset the zero of the encoders.
