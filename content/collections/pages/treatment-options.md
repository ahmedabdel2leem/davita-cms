---
id: 8a4a921b-1688-4533-bc17-6af3e4b932c9
blueprint: page
title: 'Treatment Options'
banner_link:
  external: false
big_banner: false
is_video: false
updated_by: 920a4be9-d845-49a6-a68b-ad5ed2b782b8
updated_at: 1757965574
components:
  -
    id: mfifr955
    banner:
      banner_image: about-banner.webp
      banner_title: 'Treatment Options'
      banner_description: 'Get more time back in your day. Talk with a DaVita representative or your doctor to learn more about our treatment options.'
    type: base_banner
    enabled: true
  -
    id: mfdumtqx
    buttons:
      -
        id: mfdumumy
        type: button
        enabled: true
        button:
          button_url: in-center-hemodialysis
          button_title: 'In-Center Hemodialysis'
        background_color: blue
        button_color: white
        active_background_color: yellow
      -
        id: mfdumz88
        type: button
        enabled: true
        button:
          button_url: home-dialysis
          button_title: 'Home Dialysis'
        background_color: blue
        button_color: white
        active_background_color: yellow
      -
        id: mfdun05k
        type: button
        enabled: true
        button:
          button_url: holiday-dialysis
          button_title: 'Holiday Dialysis'
        background_color: blue
        button_color: white
        active_background_color: yellow
    type: navigation_buttons
    enabled: true
    active_background_color: yellow
  -
    id: mfdun3tu
    type: text_with_image
    enabled: true
    text_and_image_group:
      image:
        - cookbook.jpg
      section_title: 'In-Center Hemodialysis'
      section_description:
        -
          type: paragraph
          content:
            -
              type: text
              text: 'Experience reliable, expert dialysis care in a welcoming clinic environment designed to support your lifestyle. In-center hemodialysis offers scheduled treatments three times a week, giving you structure, comfort, and more free time between sessions.'
        -
          type: paragraph
          content:
            -
              type: hardBreak
            -
              type: text
              text: 'With care provided by trained kidney specialists, you’ll receive personalized attention and ongoing support. Many patients also value the social interaction and peace of mind that come from being in a fully equipped medical setting.'
      button:
        button_background_color: blue
        button_url: 'entry::e59ad748-818a-46cc-9ebf-2abc30bfd8ce'
        button_text: 'View More'
  -
    id: mfdun7ct
    type: text_with_image
    enabled: true
    text_and_image_group:
      image:
        - about-banner.webp
      section_title: 'Home Dialysis'
      section_description:
        -
          type: paragraph
          content:
            -
              type: text
              text: 'Enjoy the flexibility of receiving high-quality dialysis in the comfort of your own home. Home dialysis offers a safe, effective alternative for patients seeking more control over their schedule and lifestyle.'
        -
          type: paragraph
          content:
            -
              type: hardBreak
            -
              type: text
              text: 'Whether you choose peritoneal dialysis or home hemodialysis, both options provide clinical benefits like improved recovery, better sleep, and fewer medications—while eliminating the need for frequent clinic visits. Your care, your comfort, your choice.'
      button:
        button_background_color: blue
        button_url: 'entry::64d5ceab-54a8-412f-915f-2818f7897336'
        button_text: 'View More'
  -
    id: mfduna9g
    type: text_with_image
    enabled: true
    text_and_image_group:
      image:
        - about-banner.webp
      section_title: 'Holiday Dialysis'
      section_description:
        -
          type: paragraph
          content:
            -
              type: text
              text: 'Travel confidently while staying on track with your dialysis care. DaVita’s holiday dialysis program allows you to explore new places or visit loved ones, within Saudi Arabia or abroad, without compromising your treatment.'
        -
          type: paragraph
          content:
            -
              type: text
              text: 'With coordinated care, reliable support, and access to a global network of clinics, you can enjoy your travels with a peace of mind, knowing your health is taken care of.'
      button:
        button_background_color: blue
        button_url: 'entry::c911510f-7440-4812-bb3e-421a1445a17c'
        button_text: 'View More'
  -
    id: mflj9uep
    find_center:
      -
        id: mflj9vt6
        center:
          border_color: black
          background_color: blue
          title: 'Find a Dialysis Center Near You'
          description: 'Quality care you can count on. Find a DaVita center near you and start your journey to better kidney health'
          button:
            button_background_color: blue
            button_url: /find-us
            button_text: 'FIND A CENTER'
        type: center
        enabled: true
    type: find_center
    enabled: true
---
