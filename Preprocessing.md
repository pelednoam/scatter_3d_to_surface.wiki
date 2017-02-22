First you need to create a mesh from the 3D points. Change the directory the project's directory and run the following command:

`python -m preproc.create_mesh -d file-name -r root-fol`

Where file-name is the name of the data file, without the suffix. The first 3 columns in the data file are the 3D coordinates, and the fourth column is the values. The supported files types are mat (Matlab), npy (python numpy matrix) and csv. The root-fol is the folder where the data file is located.
You can use the following flags:

* -d: Data file name, without the suffix ('data' for example) points_num x 4, where the first 3 columns are the
     x,y,z coordinates, and the fourth is the values. The supported data types are mat (matlab), npy (python)
     and csv.
* -r: Root folder, where the data file is located
* -f: Which function to run:
    * plot_perim_hist: Plot the faces perimeters histogram
    * create_mesh: Create the mesh file. The faces perimeters threshold is taken from the faces perimeters histogram
         (mean + std) or from the cmd arguments
    * all (default): Run all of the above
* --plot_perim_hist: Whether to plot the perimeters histogram or not (default is True)
* --perim_threshld: Set the perim threshold and not taking it from the hist (default is 0, so it's taken from the
                  faces perimeters histogram (mean + std)
