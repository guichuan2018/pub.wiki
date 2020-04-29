import filecmp
import os
import sys

test = 0
dcontext = 1

if test:
    base1 = "~tang/tmp/d1"
    base2 = "~tang/tmp/dd"
else:
    base1 = "~/do/f-stack"
    base2 = "~/do/yastack/fs"

if 0:
    if len(sys.argv) < 3:
        raise ValueError("Number of args " , len(sys.argv), sys.argv, "too less path arguments provided")
        print("Number of args " , len(sys.argv), sys.argv, "too less path arguments provided")
        print("   Syntax: python ddiff.py base_path_1 base_path_2")
        quit()
    base1 = sys.argv[1]
    base2 = sys.argv[2]

run_diff_command = True
verbose = 0

print("base1: ", base1)
print("base2: ", base2)


base1 = os.path.expanduser(base1)
base2 = os.path.expanduser(base2)

'''
    For the given path, get the List of all files in the directory tree 
'''
def getListOfFiles(dirName):
    # create a list of file and sub directories 
    # names in the given directory 
    listOfFile = os.listdir(dirName)
    allFiles = list()
    # Iterate over all the entries
    for entry in listOfFile:
        # Create full path
        fullPath = os.path.join(dirName, entry)
        # If entry is a directory then get the list of files in this directory 
        if os.path.isdir(fullPath):
            allFiles = allFiles + getListOfFiles(fullPath)
        else:
            allFiles.append(fullPath)
                
    return allFiles

def strip_base(l, base):
    lr = []
    for f in l:
        e = os.path.relpath(f, base)
        lr.append(e)
        if verbose > 2:
            print("  appended: ")
            print("      " + " ".join(lr))
    return lr

f_list1 = getListOfFiles(base1)
f_list2 = getListOfFiles(base2)

if verbose:
    print(f_list1)
    print(f_list2)


bs_list1 = strip_base(f_list1, base1)
bs_list2 = strip_base(f_list2, base2)

fd12 = set(bs_list1) - set(bs_list2)
fd21 = set(bs_list2) - set(bs_list1)

if verbose > 2:
    print("files in " + base1 + " but missing in " + base2)
    l12 = list(fd12)
    for i in range(len(l12)):
        print(l12[i])

    print("files in " + base2 + " but missing in " + base1)
    l21 = list(fd21)
    for i in range(len(l21)):
        print(l21[i])

common_1 = set(bs_list1) - fd12
common_2 = set(bs_list2) - fd21

common_files_set = common_1.union(common_2)
common_files = list(common_files_set)

def run_diff(common_files, base1, base2):


    for file in common_files:
        f1 = os.path.join(base1, file) 
        f2 = os.path.join(base2, file) 

        # if files differ
        if filecmp.cmp(f1, f2) == False:
            print("----- differs -----")
            print(f1)
            print(f2)
            if run_diff_command:
                if dcontext:
                    cmd = "diff -c " + f1 + " " + f2
                else:
                    cmd = "diff " + f1 + " " + f2
                print(cmd)
                os.system(cmd)
        else:
            if verbose > 3:
                print("files are identical:")
                print(f1)
                print(f2)
    
#run_diff(common_files, base1, base2)

def main():
    run_diff(common_files, base1, base2)

if __name__ == '__main__':
    main()
