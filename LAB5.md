<h3 align="center"><img src="http://r3.vehicleservicepros.com/files/base/image/VSPC/2013/12/16x9/640x360/ase-logo_11283623.jpg" alt="Logo" width=200px></h3>

#<em>*Lab Tutorial 5 Documentation*<em>

_Lab 5 to develop and unit test an ionic hybrid mashup application. The application enables the user to login/signup and to find the logo of any organization using the domain name with emotion analysis and an overview of the Company along with its Website, Category, Estd, Services offered._

> > Mashup application developed using Ionic, AngularJs, NodeJS npm package manager, Cordova plugins and Webstorm. Testing is carried out using Karma and Jasmine. 
> Api's used are 
> 1. Fullcontact for company logo and overview using the domain name. 
> 2. Indico.io for emotion analysis of the logo
> The detailed screenshots of the application are below:

<h3 align="center"><img src="https://github.com/pruthvi6767/ASEFall16/blob/master/LAB5/Documentation/land.JPG" alt="Logo" width=200px></h3>


<h3 align="center"><img src="https://github.com/pruthvi6767/ASEFall16/blob/master/LAB5/Documentation/Signup.JPG" alt="Logo" width=200px></h3>


<h3 align="center"><img src="https://github.com/pruthvi6767/ASEFall16/blob/master/LAB5/Documentation/login.JPG" alt="Logo" width=200px></h3>


<h3 align="center"><img src="https://github.com/pruthvi6767/ASEFall16/blob/master/LAB5/Documentation/Home.JPG" alt="Logo" width=200px></h3>

**Unit Testing Using Karma/Jasmine:**

`/**
 * Created by pruthvirajreddy on 9/29/2016.
 */


describe('loginCtrl', function () {
 beforeEach(module('app'));
  var $controller;
  beforeEach(inject(function(_$controller_) {

    $controller =_$controller_;
  }));

  describe('$scope.log', function () {
    it('tests login function of loginCtrl', function () {
      var $scope={};
      var controller = $controller('loginCtrl',{ $scope: $scope});
      $scope.tpaswrd1='pruthvi';
      $scope.tsflag=false;
      expect($scope.log(tpaswrd1)).toEqual(true);
      expect($scope.log("undefined")).toEqual(false);
      
    })

  })
})
`
<h3 align="center"><img src="https://github.com/pruthvi6767/ASEFall16/blob/master/LAB5/Documentation/kdebug.JPG"  alt="Logo" width=400px></h3>                     
<h3 align="center"><img src="https://github.com/pruthvi6767/ASEFall16/blob/master/LAB5/Documentation/karma.JPG"  alt="Logo" width=400px></h3>

                    


