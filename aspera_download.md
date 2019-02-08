Download ASPERA (linux version) to your home area.

Unpack (tar xvfz)
 
install (sh unpacked_file_name)

Add the bin to your path (bash_login)


You run aspera like this (if installed in your home area):

ascp -QT -l 300m -P33001 -i ~/.aspera/connect/etc/asperaweb_id_dsa.openssh era-fasp@fasp.sra.ebi.ac.uk:/vol1/fastq/SRR741/007/SRR7410907/SRR7410907_1.fastq.gz .

Enjoy!