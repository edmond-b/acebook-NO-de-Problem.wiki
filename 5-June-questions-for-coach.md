in validate.hbs file, cypress test does not pass with following code on line 8:
<p id="loginMessage">{{ loginMessage }}</p>

however, it does pass when using this code:
<p class="loginMessage">{{ loginMessage }}</p>

----

this links to cypress test:
describe("Login page", function(){
  it("login success if user credentials are correct", function(){
    cy.visit('/signup'); //will change route on refactor
    cy.get('#login-form').find('[id="email"]').type('Phillip.J.Fry@planetexpress.com')
    cy.get('#login-form').find('[id="password"]').type('12345')
    cy.get('#login-form').submit();

    cy.get('.loginMessage').should('contain', 'Login sucessful');
    // cy.get('.loginMessage').should('contain', 'Login sucessful')
  })
})