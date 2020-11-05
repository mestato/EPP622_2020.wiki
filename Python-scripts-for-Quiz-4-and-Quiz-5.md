## Quiz 4
### Question 1
``` python
# Assignment 4
# DNA and Python

# here are the input strings
upstream = 'GAAATTGGTTATATCACCAAGTCATCAACTATTTACCATATGCCAAATCCAAATCCAA'
downstream = 'GCTTAATAATAATAATTCTTATTATATATCCAGAGGCTGCTGCTCTGCCATATT'

# create a variable called my_dna that has the upstream sequence joined to the downstream sequence
my_dna = upstream + downstream
print(my_dna)

# get the total length of my_dna and store in a variable named totalLen
totalLen = len(my_dna)
print(totalLen)

# get the number of Gs in my_dna and store in a variable named gnum
gnum = my_dna.count('G')
print(gnum)

# get the number of Cs in my_dna and store in a variable named cnum
cnum = my_dna.count('C')
print(cnum)

# calculate the gc percentage and store in a variable named gc
gc = ((gnum + cnum)/totalLen) * 100

# print the gc content of my_dna
# the printed line should read "GC content is " and then print the GC content
print("GC content is " + str(gc) + '%')

# find the location of the restriction enzyme cut site A/AGCTT (HindIII) and 
# store in a variable named hindiii_location 
hindiii_location = my_dna.find('AAGCTT')

# print the hindiii_location variable
# the printed line should read "HindIII cut site is " and then the location
# note that this should print the location of the beginning (first A) in the recognition pattern
print('HindIII cut site is ' + str(hindiii_location))


# get the part of the sequence before the cut site (including the A before the 
# cut site) and print with the format:
# Before the cut site: <bases here>
print("Before the cut site: " + my_dna[ : hindiii_location + 1])

# get the part of the sequence after the cut site (including the AGCTT)
# and print with the format:
# After the cut site: <bases here>
print("After the cut site: " + my_dna[hindiii_location + 1 : ])
```

### Question 2
``` python
# open a file to read from
my_file = open("input_seqs.txt")

# open a file to wrtie to
outhandle = open("indices.txt", "w")

# iterate over each line and find the location of the adapter and put it in the output file
for seq in my_file:
	outhandle.write(str(seq.find('ATCTCGTATGCCGTCTTCTGCTTG')) + "\n")

# close all the files
my_file.close()
outhandle.close()
```

### Question 3
``` python
# make a list
cancer_sites = ['Bone Marrow', 'Breast', 'Colorectal', 'Lung']

# append the new element
cancer_sites.append("Nervous System")
print(cancer_sites)

# reverse the list
cancer_sites.reverse()
print("After reversing: " + str(cancer_sites))

# print the reversed list out in upper case
for site in cancer_sites:
	print(site.upper())
```

## Quiz 5
### Question 1
``` python
# initiate the function
def trim_adapter(dna, adapter):
	# find the location of the first base of the adapter in dna
	index = dna.find(adapter)
	# using the index and length of the adapter select the portion of dna after the adapter sequence
	clean_dna = dna[index + len(adapter) : ]
	# return original dna if adapter is not found
	if dna.find(adapter) == -1:
		return dna
	else:
		return clean_dna

assert trim_adapter('ACGGGTTT', 'GGG') == "TTT"
assert trim_adapter('ACGGGTTT', 'GG') == 'GTTT'
assert trim_adapter('ACGGGTTT', 'CGGG') == 'TTT'
assert trim_adapter('AATCTCGTATGCCGTCTTCTGCTTGTTTTTTTTTT', 'ATCTCGTATGCCGTCTTCTGCTTG') == 'TTTTTTTTTT'
assert trim_adapter('AATCTCGTATGCCGTCTTCTGCTTGTTTTTTTTTT', "") == 'AATCTCGTATGCCGTCTTCTGCTTGTTTTTTTTTT'
assert trim_adapter('AAA','CCC') == 'AAA'
```

### Question 2
``` python
# initiate the function
def at_content_50(seq):
	# count the number of A
	a_count = seq.count('A')
	# count the number of T
	t_count = seq.count('T')
	seq_length = len(seq)
	# calculate AT content
	at_content = (a_count + t_count)/seq_length
	return at_content

seq_list = ['ATCGGCCCGTA', 'ATCGTCGTAT', 'CGCGCTTTTA', 'ATCCGTGCGTAGCTA', 'ATCGCTAGCGTCA']

# loop over the list and only print out those sequences which have AT content equal to or more than 0.50
for dna in seq_list:
	if at_content_50(dna) >= 0.50:
		print("Sequence " + dna + " has an AT content of " + str(at_content_50(dna)))
```

### Question 3
``` python
trees = ["Quercus velutina", "Castanea pumila", "Cornus florida", "Quercus macrocarpa", "Castanea dentata", "Quercus montana", "Cornus kousa", "Quercus robur", "Cornus canadensis", "Quercus rubra", "Castanea sativa"]

# open all the files to write to
quercus = open("quercus.txt", 'w')
castanea = open("castanea.txt", 'w')
cornus = open("cornus.txt", "w")

# loop over the list and use the method startswith() to put each tree in respective files
for tree in trees:
	if tree.startswith('Quercus'):
		quercus.write(tree + "\n")
	elif tree.startswith("Cornus"):
		cornus.write(tree + "\n")
	else:
		castanea.write(tree + "\n")

# close the files
quercus.close()
cornus.close()
castanea.close()

# EC
# open the files
fagaceae = open("Fagaceae.txt", "w")
cornaceae = open("Cornaceae.txt", "w")
unknown = open("Unknown_Family.txt", "w")

trees_extended = ["Quercus velutina", "Arabidopsis thaliana", "Castanea pumila", "Cornus florida", "Quercus macrocarpa", "Castanea dentata", "Quercus montana", "Fraxinus pennsylvanica", "Cornus kousa", "Quercus robur", "Cornus canadensis", "Quercus rubra", "Castanea sativa", "Prunus persica"]

# put the quercus and castanea trees in fagaceae file, cornus trees in cornaceae and others in unknown
for tree in trees_extended:
	if tree.startswith("Quercus") or tree.startswith("Castanea"):
		fagaceae.write(tree + "\n")
	elif tree.startswith("Cornus"):
		cornaceae.write(tree + "\n")
	else:
		unknown.write(tree + "\n")

# close the files
fagaceae.close()
cornaceae.close()
unknown.close()
```