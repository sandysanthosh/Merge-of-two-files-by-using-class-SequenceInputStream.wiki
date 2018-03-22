Welcome to the Merge-of-two-files-by-using-class-SequenceInputStream wiki!

public class merge()
{

merge mg= new merger();
m.merge();

private voidmerge()
try{
fileInputStream file1=new fileInputStream ("E:\\java\\textt.txt");
fileInputStream file2=new fileInputStream ("E:\\java\\textt.txt1");
SequenceInputStream sis=new SequenceInputStream (file2,file2);
fileOutputStream fout=new fileOutputStream("E:\\java\\exam.txt");
int i;
while((i=sis.read()!=null))
{
System.out.println((char)i);
fos.write();
}
}
fos.close();
sis.close();
file2.close();
file1.close();
catch(Exception e)
{
e.printStackTrace();
}
}



