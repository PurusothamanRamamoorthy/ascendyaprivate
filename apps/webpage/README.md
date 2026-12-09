# asceNDYA website

A single-page website for asceNDYA LLP. Plain HTML, CSS and JavaScript -
no build step, no frameworks, no dependencies to install.

## Files

    index.html        The entire site: HTML + CSS + JavaScript in one file
    images/           Put hero-truck.jpg and founder.jpg here (see images/README.txt)

## To view it

Double-click `index.html`. It opens in your browser and works offline.
(With no internet it falls back to your system fonts; the layout is unchanged.)

## To edit it

Open `index.html` in any text editor - VS Code, Sublime Text, even TextEdit.

    Lines    1-28     Page title, description, social preview tags, favicon
    Lines   34-79     Colour and font variables - change a colour once here
                      and it updates across the whole site
    Lines   80-275    Styling, grouped by section
    Lines  277-299    Responsive rules (tablet and phone)
    Lines  305-740    Page content, section by section
    Lines  741-860    JavaScript: mobile menu, form tabs, form submission

Brand colours:

    --navy        #0A295C   structure
    --navy-deep   #07183A   dark sections
    --orange      #F2832C   buttons, highlights, accents

## Before you publish

1. Add the two photos to `images/`.
2. Update the four URLs marked with a comment near the top of `<head>`
   to your final domain (canonical, og:url, og:image, twitter:image).
3. Remove the `noindex, nofollow` header your Cloudflare Worker currently
   sends, so search engines can list the site.
4. Confirm the contact form reaches a mailbox someone checks. It posts to
   /api/inquiry, the same endpoint your current site uses.
5. Add a privacy notice - the form collects names, phone numbers and emails.

## Note on the domain

The site shows niranjan.kumar@ascendya.com and www.asceNDYA.com. The domain
ascendya.com is registered to someone else through Spaceship, Inc. and is
parked on Afternic nameservers, which usually means it is listed for sale.
Confirm you own it before printing that address anywhere.
