Welcome to the how-to-implement-JavaScript-ONchange-form-submit-in-php-and-get-data-in-return wiki!
<?php
   if(isset($_GET["table"])){
      $num=$_GET["table"];
       
for($i=1;$i<=10;$i++){
	echo $i.' x '.$num.'='.$i*$num;
	echo '<br>';
}
   }
?>
<form>
<select name="table" onchange="this.form.submit()" >
    <option value="-">choose your tables</option>

<?php for($tab=2; $tab<=1000; $tab++){
?>    
    <option value="<?php echo $tab;?>"> <?php echo $tab;?></option>
  
<?php }?>
</select>
</form>

