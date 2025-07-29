// Online Javascript Editor for free
// Write, Edit and Run your Javascript code using JS Online Compiler

function add()
{
let data=arguments;
let sum=0;
console.log(data);
for(let i=0;i<data.length;i++)
{
   sum=sum+data[i]; 
}
  return sum;
}
console.log(add(1,2,3))