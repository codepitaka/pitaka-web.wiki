2020/01/27, version 1.00

### Document Revision History
> Rev. 1.00 2020-01-27 - initial version


# Pitaka(web): Specification Document

## Post Detail Page
`/blog={blog_id}/post={post_id}/`


## Post Create Page
`/blog={blog_id}/create/`


## Post Draft Page
`/blog={blog_id}/post={post_id}/draft/`


## Post Edit Page
`/blog={blog_id}/post={post_id}/edit/`


## Posts Page
`/blog={blog_id}/posts={published, draft}/`

Posts Page에서는 기본적으로 일정한 개수(20개)의 published 또는 draft 상태의 post들을 보여준다. 각 post들은 가로로 길쭉한 형태의 card 형식을 가지며, title, subtitle, author(user의 name), created_at, updated_at의 정보를 표시한다. 각 card를 클릭하면 해당하는 post의 Post Detail Page로 이동한다.

해당 페이지에서 보여지는 post들을 published/draft로 선택하여 필터하는 버튼이 존재한다. Posts Page의 default 필터 조건은 'published'로 한다. draft는 해당 blog의 owner 또는 member만 조회 가능하다. 하단부에 존재하는 'View More' 버튼 또는 infinite scroll 기능을 통해 추가적인 post들을 조회할 수 있다.

### Acceptance test
**1**
```
Feature: Users can see published posts written by members of the specific blog.

Scenario: View published posts of the blog “test blog”
Given I am on ‘Posts Page’ of the blog “test blog”
Then I should see published posts written by members of the blog.
```

**2**
```
Feature: Users can see draft posts written by members of the specific blog.

Scenario: View draft posts of the blog “test blog”
Given I am on ‘Posts Page’ of the blog “test blog”
Then I should see published posts written by members of the blog.
When I select 'draft' on the filter of the page,
Then I should see draft posts written by members of the blog.
```