# Some important step and code Add question page

## steps

 1. here first insert question title and question.
 2. then add ques level & question level use uniq key in database table row.
 3. in php script anather query check duplicate ques level.
 4. if duplicate level then select level id and insert level id only in map table.
 5. else insert question level and select insert level id from insert query.
 6. insert in map table question insert id and question level id.

## screeshot 
   <img src="https://github.com/ShadipBanik/BasicPhpTutorial/blob/master/resources/screenshot/Add_question.PNG?raw=true" width="500" height="300">&nbsp;

## Here php script using code
    <?php
          include '../include/connect.php';
          $qs_title = $_POST['qs_title'];
          $qs_qus = $_POST['qs_qus'];
          if($qs_title !=="" && $qs_qus !=="" && !empty($_POST['lvl_out']) ){
          $lvl_out=$_POST['lvl_out'];
          $query = "INSERT INTO `qustion` (title,qustion,create_date) VALUES ('$qs_title','$qs_qus',CURRENT_DATE)";
          //here first insert question title and question
          $run    = mysqli_query($conn, $query);
          if($run == true)
        {
            $qus_id = mysqli_insert_id($conn);
                 $temp=count($lvl_out);
                 for ($i=0; $i<=$temp-1 ; $i++) {                // echo "hi";
                 $rs=$lvl_out[$i];
                 // this for loop using mulitpule level add.
                 $check="SELECT lvl_name,lvl_ID FROM quslevel WHERE lvl_name='$rs'"; 
                 //this query check duplicate ques level
                 $chck_lvl=mysqli_query($conn,$check);
                
                if(mysqli_num_rows($chck_lvl)>0){
                     //if duplicate level then select level id 
                 while($lrw=mysqli_fetch_array($chck_lvl)){
                      $lvl_name=$lrw['lvl_name'];
                      $lvl_id=$lrw['lvl_ID'];
                      $lvl_insrt = "INSERT INTO question_label (quest_id,label_id) VALUES ({$qus_id},{$lvl_id})";
                      $lvl_check= mysqli_query($conn,$lvl_insrt);
                      //insert only level id in map table
                    }
                  }
                   else {
                    //else insert question level 
                    $sql="INSERT INTO quslevel (lvl_name,create_date) VALUES ('$rs',CURRENT_DATE)";
                    $lvl = mysqli_query($conn,$sql);
                    // echo "hello";
                    $skil_id = mysqli_insert_id($conn);
                    //select insert level id from insert query and insert this id mapping table
                    $map = "INSERT INTO question_label (quest_id,label_id) VALUES ({$qus_id},{$skil_id})";
                    $map_tr= mysqli_query($conn,$map);
                    }
                }
                echo '<div class="alert alert-success alert-dismissible ">
                <button type="button" class="close" data-dismiss="alert">&times;</button>
                 Sucessfully add your question.
                </div>';
              }
         exit(mysqli_error($conn));
         }
      else{
        echo '
           <div class="alert alert-warning alert-dismissible ">
           <button type="button" class="close" data-dismiss="alert">&times;</button>
           Please fill up  your blank field!
           </div>
           ';
         }
      ?>

## Question level suugestion.
 
## screenshot

<img src="https://github.com/ShadipBanik/BasicPhpTutorial/blob/master/resources/screenshot/Level_Suggestion.PNG?raw=true" width="500" height="300">&nbsp;

#### 1. level suugestion php script 
    <?php
          include '../include/connect.php';
          if(!empty($_POST["keyword"])) {
          $query ="SELECT * FROM quslevel WHERE lvl_name like '" . $_POST["keyword"] ."%' ORDER BY lvl_name LIMIT 0,6";
          // suggest name with matching letter
          $result = mysqli_query($conn,$query);
          if(!empty($result)) {
     ?>
         <ul class="list-group"  id="lvl_list">
     <?php
       foreach($result as $level_name) {
      ?>
      <li class="list-group-item" onClick="selectCountry('<?php echo $level_name["lvl_name"]; ?>');"><?php echo 
      $level_name["lvl_name"]; ?></li>
      <?php } ?>
     </ul>
    <?php 
      } 
     } 
    ?>
 #### 2. Using ajax script
           
       // Add qus lvl autocomplete
       // suggest name with matching letter
       $(document).ready(function(){
	    $("#lvl").keyup(function(){
		$.ajax({
		type: "POST",
		url: "../user_management/system/atocmplt_lvl.php",
		data:'keyword='+$(this).val(),
		// beforeSend: function(){
		// 	$("#lvl").css("background","#FFF url(LoaderIcon.gif) no-repeat 165px");
		// },
		success: function(data){
			$("#suggesstion-box").show();
			$("#suggesstion-box").html(data);
			$("#lvl").css("background","#FFF");
		 }
		});
	    });
       });
       //To select level name
       function selectlvl(val) {
       $("#lvl").val(val);
       $("#suggesstion-box").hide();
    }