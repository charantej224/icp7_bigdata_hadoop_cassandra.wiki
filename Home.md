# Hadoop Cassandra
Cassandra is NOSQL database which is higly scalable and efficient in handling huge amounts of data over distrubuted low cost machine. Replication factor with in cassandra helps to ensure there would be no downtime during the scaling of the system and even in system failures. 

## Requirements on Ubuntu 18.04
1. Java
2. Python
3. Cassandra
4. apt

## Installation Procedure:  
1. Install Oracle JDK8.  
   Check Version of Oracle installed java -version  
2. Install Python 2.7  
   Check Python version using Python shell command.  
3. add application manager for ubuntu -   
   echo "deb http://www.apache.org/dist/cassandra/debian 36x main" | sudo tee -a   
 /etc/apt/sources.list.d/cassandra.sources.list  
4. adding keys to application manager.  
   curl https://www.apache.org/dist/cassandra/KEYS | sudo apt-key add -  
5. application manager udpate to get the utilities  
   sudo apt-get update  
6. install cassandra as follows  
   sudo apt-get install cassandra  
7. check the status of the cassandra node.  
   nodetool status  

Creating a namespace :  
![](https://github.com/charantej224/icp7_bigdata_hadoop_cassandra/blob/master/images/Screenshot%20from%202019-10-08%2015-02-23.png)  

Creating a table (with name space created):  

![](https://github.com/charantej224/icp7_bigdata_hadoop_cassandra/blob/master/images/Screenshot%20from%202019-10-08%2014-46-57.png)  
![](https://github.com/charantej224/icp7_bigdata_hadoop_cassandra/blob/master/images/Screenshot%20from%202019-10-08%2014-48-00.png)  

## Problem 1 : List the empID,ename,jobtitle,and hiredate of employee from the employee table.  
### Command : select employee_id,last_name,job_title,hire_date from employees;  
![](https://github.com/charantej224/icp7_bigdata_hadoop_cassandra/blob/master/images/Screenshot%20from%202019-10-08%2014-54-54.png)  
## Problem 2 : List the name,salary of the employees who are clerks.  
### Command : select last_name,salary from employees where job_title = 'CLERK';  
![](https://github.com/charantej224/icp7_bigdata_hadoop_cassandra/blob/master/images/Screenshot%20from%202019-10-08%2014-55-02.png)  
## Problem 3 : List the name,job,salary of every employee joined on ‘february18,2000’,  
### Command : select last_name,job_title,salary from employees where hire_date = '2000-02-18';  
![](https://github.com/charantej224/icp7_bigdata_hadoop_cassandra/blob/master/images/Screenshot%20from%202019-10-08%2014-55-13.png)  
## Problem 4 : List name and annual salary of all the employees. - no airthamatic support for cassandra  
### Command : select last_name, salary from employees;  
![](https://github.com/charantej224/icp7_bigdata_hadoop_cassandra/blob/master/images/Screenshot%20from%202019-10-08%2014-55-23.png)  
## Problem 5 : Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.  
### Command : select last_name,salary,manager_id from employees where salary = 45000;  
![](https://github.com/charantej224/icp7_bigdata_hadoop_cassandra/blob/master/images/Screenshot%20from%202019-10-08%2014-55-35.png)  

## Screen Shot for the Problems:  
![](https://github.com/charantej224/icp7_bigdata_hadoop_cassandra/blob/master/images/Screenshot%20from%202019-10-08%2014-48-31.png)  
![](https://github.com/charantej224/icp7_bigdata_hadoop_cassandra/blob/master/images/Screenshot%20from%202019-10-08%2014-49-00.png)  

### References:
* Cassandra documentatation : http://cassandra.apache.org/doc/latest/
* https://docs.datastax.com/en/archived/cassandra/3.0/
