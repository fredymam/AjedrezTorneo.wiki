**1. Convert Date to String**

SimpleDateFormat sdf = new SimpleDateFormat("dd/M/yyyy");
String date = sdf.format(new Date());
System.out.println(date); 


**2. Convert String to Date.**

`SimpleDateFormat sdf = new SimpleDateFormat("dd-M-yyyy hh:mm:ss");
String dateInString = "31-12-2016 10:11:05";
Date date = sdf.parse(dateInString);
System.out.println(date);`