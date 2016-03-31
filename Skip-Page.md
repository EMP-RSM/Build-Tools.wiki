<div><script>
jQuery().ready(function(){
var x = jQuery('[type=text], select, [type=radio], [type=checkbox]').length;
//console.log(x);
if(x <= 0)
{
jQuery('*').css("display","none"); 
jQuery('[name=submitForm]').click(); 
}
});</script></div>
