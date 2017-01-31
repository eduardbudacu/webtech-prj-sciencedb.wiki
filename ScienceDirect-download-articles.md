$('.checkBox').attr('checked', true);
$("#multiPdfIcon").click();
//wait
setTimeout(function(){
   $("#ddm").click();
}, 7000);

setTimeout(function() {
   $('.checkBox').attr('checked', false);
   $('#rsRightCol > div > div.navigation > div.paginationBar > input:nth-child(3)').click();
}, 14000);