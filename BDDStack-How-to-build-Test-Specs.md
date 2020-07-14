# Specifications
In BDDStack we implement our user stories in `specs` or specifications.
The following is a typical spec:

```groovy
package specs

import pages.HomePage
import spock.lang.*

@Title("Short description")

@Narrative("""
Example: As an viewer user
I want use the comfort admin application
So that I can see the submissions
""")

@Issue("<jira Ticket url>")

@Stepwise //Executes the tests sequentially

class ReviewUserSpec extends BaseSpec {

  def "As a viewer user, I want to to log in into the Comfort admin application."() {
    when: "I login as Viewer"
    then: 'I see the menu page."'
  }

  def "As a viewer, I want review the submissions for Mines"() {
    when: "I am at the home page"
    then: "I click on Mines Admin"
  }

  def "As a viewer, I want to open a submission"() {
    when: "I am at the admin page"
    then: "I click on the first submmision"
  }
}

```

