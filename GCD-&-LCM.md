# GCD & LCM some important logic and codes.
## Screenshot
   <img src="https://github.com/ShadipBanik/BasicPhpTutorial/blob/master/resources/screenshot/GCD_of_two_number.PNG?raw=true" width="500" height="300">

## GCD logic
    
      while($nmb1!=$nmb2)
     // this loop runing for $nmb1 not equal to $nmb2
     {
        if($nmb1>$nmb2)
          //check $nmb1 greater than $nmb2
            {
           $nmb1=$nmb1-$nmb2; //if numb1 greater than $nmb2 then $nmb2 substract from $nmb1 and result store in $nmb1 
            }
        else{
            //else $numb2 greater than $nmb1 then $nmb1 substract from $nmb2 and result store in $nmb2
          $nmb2=$nmb2-$nmb1;
          }
      }
and last moment we find gcd of two number.

## LCM logic
## Screenshot
 <img src="https://github.com/ShadipBanik/BasicPhpTutorial/blob/master/resources/screenshot/LCM_of_two_number.PNG?raw=true" width="500" height="300">

 ###  1.first find two number of gcd.

            while($nmb1!=$nmb2)
           // this loop runing for $nmb1 not equal to $nmb2
        {
           if($nmb1>$nmb2)
           //check $nmb1 greater than $nmb2
            {
           $nmb1=$nmb1-$nmb2; //if numb1 greater than $nmb2 then $nmb2 substract from $nmb1 and result store in $nmb1 
            }
        else{
            //else $numb2 greater than $nmb1 then $nmb1 substract from $nmb2 and result store in $nmb2
          $nmb2=$nmb2-$nmb1;
          }
        }
      $gcd=$nmb1

    and last moment we find gcd of two number.

  ### 2. then  multiply result of two number divided by gcd number.
           `
           $gcd=$nmb1; //here store gcd result
           $lcm=($x*$y)/$gcd;   // here multiply result of two number divided by gcd number.
          `