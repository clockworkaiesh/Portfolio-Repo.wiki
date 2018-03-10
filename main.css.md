@import url('https://fonts.googleapis.com/css?family=Bree+Serif|Gloria+Hallelujah');

body {
  margin: 0;
  padding: 0;
  
}

#particles-js{ 
 position: relative;
 height: 650px; 
 background-color: #a8a7a8; 

}
/* ### CSS FOR NAVBAR ### */
nav {
    width: 100%;
    margin: 0;
}
nav ul {
    background-color: #363636;
    overflow: hidden;
    margin: 0;
    padding: 0;
}
ul.topnav li{
    list-style: none;
    float: left;
  
}
ul.topnav li.topnav-right{
    float: right;
}
ul.topnav li a{
    display: block;
    text-decoration: none;
    min-height: 16px;
    text-align: center;
    padding: 14px;
    text-transform: uppercase;
    color: #a8a7a8;
}
ul.topnav li a:hover{
    background-color: #cc527a;
    color:#fff;
}
ul.topnav li.dropdownIcon{
    display: none;
}
li.logo {
  top: 2%;
  font-size: 25px;
  font-family: 'Gloria Hallelujah', cursive;
letter-spacing: 2px;
}


/* ### BANNER TEXT WRAPPER ### */
.banner-text-wrapper {
  width: 100%;
  position: absolute;
  top:30%;
  color: #363636;
  text-align: center;
  line-height:30px;
}
.banner-text-wrapper p.skills {
  font-size: 18px;
  color: #e8175d;
  font-weight:bolder;
  text-shadow: 2px 4px 4px #777;
}
.banner-text-wrapper .title {
  font-size: 70px;
  line-height: 70px;
  font-family: 'Bree Serif', serif;
}
.banner-text-wrapper img#avatar {
  bottom:50px;
  width:200px;
  height:200px;
  max-width:100%;
  border: 2px solid #363636;
  border-radius: 50%;
}
.banner-text-wrapper h2.sub-title {
 text-transform: uppercase;
 font-family: 'Bree Serif', serif;
  letter-spacing: 8px;
  font-weight: lighter;
  font-size: 20px;
}

/* ### ================  GRID SYSTEM CSS  =================  ###*/

.container {
    width: 100%;
    margin: auto;
    padding-top:4%;
    padding-bottom: 4%;
    height: auto;
}

.row{
    width: 100%;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
}
.row::after {
    clear: both;
    display: table;
    content: "";
}


.col-1{width: 8.33%;}
.col-2{width: 16.66%;}
.col-3{width: 25%;}
.col-4{width: 33.33%;}
.col-5{width: 41.66%;}
.col-6{width: 50%;}
.col-7{width: 58.33%;}
.col-8{width: 66.66%;}
.col-9{width: 75%;}
.col-10{width: 83.33%;}
.col-11{width: 91.66%;}
.col-12{width: 100%;}

* {
  box-sizing: border-box;
}


/* ###  SECTION ONE ###*/

#section-1 {
  background-color: #e8175d;
  background: #cc527a; /*for browsers that dont support gradients*/
    
    background: -webkit-linear-gradient(#cc527a, #e8175d); /*for safari 5.1 to 6.0*/
    
    background: -o-linear-gradient(#cc527a,#e8175d); /*for opera 11.1 to 12.0*/
    
    background: -moz-linear-gradient(#cc527a,#e8175d); /*for firefox 3.6 to 15*/
    
    background: linear-gradient(#cc527a,#e8175d); /*standard syntax*/
  max-width: 100%;
  font-family: 'Bree Serif', serif;
  color: #fff;
  font-weight: lighter;
  padding-left: 10%;
  padding-right: 10%;
  text-align: center;
  line-height: 30px;
}
#section-1 h1 {
  font-family: 'Gloria Hallelujah', cursive;
  color: #fff;
  padding: 4%; 

}
.divider image {
  max-width: 100%;
}


/* ###  SECTION PORTFOLIO ###*/


#section-portfolio h1{

  font-family: 'Gloria Hallelujah', cursive;
  color: #363636;
  padding: 4%; 
  text-shadow: 1px 4px 4px #cc527a;
  font-size: 45px;
  font-weight: bold;


}
div.image-box {
  text-align: center;
  margin: 24px;
  padding: 36px 24px 40px 24px;
}
div.image {
  width: 100%;
}


/* ###  SECTION CONTACT ###*/
#section-contact {
  background-image: url(https://s20.postimg.org/t1x6i1rrx/contact-background.jpg);
  background-size: cover;
  background-repeat: no-repeat;
}

#section-contact h1 {
  color: #888;
  font-family: 'Gloria Hallelujah', cursive;
  font-size: 45px;
  font-weight: bold;
}

#contact {
  letter-spacing: 1px;
  padding: 80px;
  color: #888;
  font-family: 'Bree Serif', serif;
  font-weight: lighter;
}
#form {
  letter-spacing: 1px;
  padding: 120px;
  font-family: 'Bree Serif', serif;
  color: #fff;
  font-weight: lighter;
}
#email {
    background-color:rgba(0, 0, 0, 0);
    color:white;
    border: none;
    border-bottom: 1px solid #cc527a;
    outline:none;
    height:30px;
    transition:height 1s;
    -webkit-transition:height 1s;
    
}
#btn {
  background-color:rgba(888, 999, 999, 0.1);
    color:white;
    border: none;
    outline:none;
    height:30px;
    font-family: 'Bree Serif', serif;
}
#btn:hover {
  background-color: #cc527a;
}
#email:focus {
    height:50px;
    font-size:16px;
    background-color: #111;
}
p#social {
  font-size: 15px;
}

#skills {
  background-color: #333;
  max-width: 100%;
  padding-left: 10%;
  padding-right: 10%;
  text-align: center;
  line-height: 30px;
}
.devicon-html5-plain,
.devicon-css3-plain,
.devicon-javascript-plain,
.devicon-jquery-plain,
.devicon-php-plain,
.devicon-mysql-plain,
.devicon-bootstrap-plain,
.devicon-wordpress-plain,
.devicon-github-plain,
.devicon-heroku-original,
.devicon-laravel-plain,
.devicon-sass-original,
.devicon-codeigniter-plain,
.devicon-visualstudio-plain,
.devicon-nodejs-plain,
.devicon-angularjs-plain {
  font-size: 4em; 
}

.footer {
    width: 100%;
    margin: auto;
    background-color: #222;
    height: 100px;
    color: #999;
}
























@media screen and (max-width:360px) {
 .banner-text-wrapper {
    line-height:10px;
    margin-top:20px;
  }
 .banner-text-wrapper img#avatar {
    bottom:100px;
    width:150px;
    height:150px;
    max-width:100%;
    border: 2px solid #363636;
    border-radius: 50%;
}
  .banner-text-wrapper p.skills {
    margin-top: 25px;
    font-size: 7px;
    letter-spacing: 2px;
  }
  .banner-text-wrapper .title {
    font-size: 20px;
    line-height: 38px;
  }
  .banner-text-wrapper h2.sub-title {
    font-size: 8px;
  }
}

@media screen and (max-width: 680px) {
.devicon-html5-plain,
.devicon-css3-plain,
.devicon-javascript-plain,
.devicon-jquery-plain,
.devicon-php-plain,
.devicon-mysql-plain,
.devicon-bootstrap-plain,
.devicon-wordpress-plain,
.devicon-github-plain,
.devicon-heroku-original,
.devicon-laravel-plain,
.devicon-sass-original,
.devicon-codeigniter-plain,
.devicon-visualstudio-plain,
.devicon-nodejs-plain,
.devicon-angularjs-plain {
  font-size: 2em;
}
 #contact p{
  font-size: 15px;

 }
  .col-4,
  .col-6 {
    width: 100%;
    margin: 0;
  }
  .divide image{
    max-width: 50%;
  }
  div.image-box {
    padding: 5px;
    display: block;
  }
  
  ul.topnav li:not(:nth-child(1)){
    display: none;
  }
 
  ul.topnav li.dropdownIcon {
    display: block;
    float: right;
  }
  ul.topnav.responsive li.dropdownIcon {
    position: absolute;
    top: 0;
    right: 0;
  }
  ul.topnav.responsive {
    position: relative;
  }
   ul.topnav.responsive li {
    display: inline;
    float: none; 
    font-size: 10px;
  }
   ul.topnav.responsive li a {
    display: block;
    text-align: left;
  }
 img.logo-pic {
    width: 50px;
    height: 50px;
  }
  .banner-text-wrapper {
    line-height:20px;
  }
  .banner-text-wrapper p.skills {
    font-size: 14px;
  }
  .banner-text-wrapper .title {
    font-size: 50px;
  }
  .banner-text-wrapper h2.sub-title {
    font-size: 17px;
  }


  #about p{
  text-align: center;
  font-size: 15px;
  text-align: center;
  line-height: 25px;
}
#contact img {
  width: 30px;
  height: 30px;
}
p#social {
  font-size: 12px;
}

h1#social {
  font-size: 28px;
  letter-spacing: 0;
}

}
