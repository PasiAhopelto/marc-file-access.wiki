# Marc File Access

MARC File Access is a Java library released under Apache License for reading and writing binary MARC records from and to file. It's intended primary use is to allow reading of MARC binary records as provided by Library of Congress catalogue for conversion purposes. 

UNIMARC is an international standard that specifies format structure for bibliographics records. In addition to UNIMARC, several national MARC standards exist. 

## Installation

1. Clone marc-file-access repository
1. Build it with mvn clean install
1. Add marc-file-access-VERSION.jar to your classpath
1. Optionally run acceptance tests with mvn verify

## Usage

THIS NEEDS TO BE UPDATED TO 1.0 LEVEL

### Instantiate record reader, and read list of records from file

    RecordReader recordReader = (RecordReader) new ClassPathXmlApplicationContext(RecordReader.class.getName() + ".xml").getBean("marcFileReader");
    List<Record> records = recordReader.read(new FileInputStream("input.marc"));

### Create record containing field and subfields 

    Record record = new Record("Example");
    Field field = new Field(50, '0', '0');
    field.getSubFields().add(new SubField('a', "VM299.7.N4"));
    field.getSubFields().add(new SubField('b', "S48 1997"));
    record.getFields().add(field);

### Write records to a file

    RecordWriter recordWriter = (RecordWriter) new ClassPathXmlApplicationContext(RecordWriter.class.getName() + ".xml").getBean("marcFileWriter");
    recordWriter.write(new FileOutputStream("output.marc"), records);`