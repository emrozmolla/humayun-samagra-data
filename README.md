# হুমায়ূন সমগ্র — GitHub ডেটা স্ট্রাকচার

প্রতিটি বইয়ের জন্য আলাদা ফোল্ডার ব্যবহার করুন:

```text
books/
  <bookId>/
    <chapterId>.txt
```

উদাহরণ (নন্দিত নরকে):
```text
books/novel-01/novel-01-ch1.txt   (রাবেয়া)
books/novel-01/novel-01-ch2.txt   (মাস্টার কাকা)
books/novel-01/novel-01-ch3.txt   (মা)
```

## সকল বই ও পর্বের ID তালিকা

| Book ID | বইয়ের নাম | পর্ব ID সমূহ |
|---|---|---|
| `novel-01` | নন্দিত নরকে | `novel-01-ch1`, `novel-01-ch2`, `novel-01-ch3`, `novel-01-ch4`, `novel-01-ch5`, `novel-01-ch6`,`novel-01-ch7` |
| `novel-02` | শঙ্খনীল কারাগার | `novel-02-ch1`, `novel-02-ch2` |
| `novel-03` | জোছনা ও জননীর গল্প | `novel-03-ch1`, `novel-03-ch2` |
| `novel-04` | মধ্যাহ্ন | `novel-04-ch1`, `novel-04-ch2` |
| `novel-05` | বাদশাহ নামদার | `novel-05-ch1`, `novel-05-ch2` |
| `novel-06` | কোথাও কেউ নেই | `novel-06-ch1`, `novel-06-ch2` |
| `novel-07` | আগুনের পরশমণি | `novel-07-ch1`, `novel-07-ch2` |
| `novel-08` | মাতাল হাওয়া | `novel-08-ch1`, `novel-08-ch2` |
| `novel-09` | লীলাবতী | `novel-09-ch1`, `novel-09-ch2` |
| `novel-10` | অপেক্ষা | `novel-10-ch1`, `novel-10-ch2` |
| `novel-11` | কবি | `novel-11-ch1`, `novel-11-ch2` |
| `novel-12` | দেয়াল | `novel-12-ch1`, `novel-12-ch2` |
| `himu-01` | ময়ূরাক্ষী | `himu-01-ch1`, `himu-01-ch2` |
| `himu-02` | হিমু | `himu-02-ch1`, `himu-02-ch2` |
| `himu-03` | পারাপার | `himu-03-ch1` |
| `himu-04` | দরজার ওপাশে | `himu-04-ch1` |
| `himu-05` | হিমুর হাতে কয়েকটি নীলপদ্ম | `himu-05-ch1` |
| `himu-06` | এবং হিমু | `himu-06-ch1` |
| `himu-07` | হিমুর দ্বিতীয় প্রহর | `himu-07-ch1` |
| `himu-08` | হিমুর রূপালী রাত্রি | `himu-08-ch1` |
| `himu-09` | একজন হিমু কয়েকটি ঝিঁঝি পোকা | `himu-09-ch1` |
| `himu-10` | হলুদ হিমু কালো র‍্যাব | `himu-10-ch1` |
| `himu-11` | তোমাদের এই নগরে | `himu-11-ch1` |
| `himu-12` | চলে যায় বসন্তের দিন | `himu-12-ch1` |
| `himu-13` | সে আসে ধীরে | `himu-13-ch1` |
| `himu-14` | আঙ্গুল কাটা জগলু | `himu-14-ch1` |
| `himu-15` | আজ হিমুর বিয়ে | `himu-15-ch1` |
| `himu-16` | হিমু রিমান্ডে | `himu-16-ch1` |
| `himu-17` | হিমুর মধ্যদুপুর | `himu-17-ch1` |
| `himu-18` | হিমুর নীল জোছনা | `himu-18-ch1` |
| `himu-19` | হিমুর আছে জল | `himu-19-ch1` |
| `himu-20` | হিমু এবং একটি রাশিয়ান পরী | `himu-20-ch1` |
| `himu-21` | হিমু এবং হার্ভার্ড পিএইচডি বল্টু ভাই | `himu-21-ch1` |
| `misir-ali-01` | দেবী | `misir-ali-01-ch1`, `misir-ali-01-ch2` |
| `misir-ali-02` | নিশীথিনী | `misir-ali-02-ch1` |
| `misir-ali-03` | অন্যভুবন | `misir-ali-03-ch1` |
| `misir-ali-04` | বাঘবন্দী মিসির আলি | `misir-ali-04-ch1` |
| `misir-ali-05` | নিষাদ | `misir-ali-05-ch1` |
| `misir-ali-06` | বৃহন্নলা | `misir-ali-06-ch1` |
| `misir-ali-07` | ভয় | `misir-ali-07-ch1` |
| `misir-ali-08` | বিপদ | `misir-ali-08-ch1` |
| `misir-ali-09` | অনীশ | `misir-ali-09-ch1` |
| `misir-ali-10` | মিসির আলির অমীমাংসিত রহস্য | `misir-ali-10-ch1` |
| `misir-ali-11` | আমি এবং আমরা | `misir-ali-11-ch1` |
| `misir-ali-12` | তন্দ্রাবিলাস | `misir-ali-12-ch1` |
| `misir-ali-13` | আমিই মিসির আলি | `misir-ali-13-ch1` |
| `misir-ali-14` | কহেন কবি কালিদাস | `misir-ali-14-ch1` |
| `misir-ali-15` | হরতন ইশকাপন | `misir-ali-15-ch1` |
| `misir-ali-16` | মিসির আলির চশমা | `misir-ali-16-ch1` |
| `misir-ali-17` | মিসির আলি! আপনি কোথায়? | `misir-ali-17-ch1` |
| `misir-ali-18` | মিসির আলি UNSOLVED | `misir-ali-18-ch1` |
| `misir-ali-19` | নলিনী বাবু বি.এস.সি | `misir-ali-19-ch1` |
| `misir-ali-20` | পুফি | `misir-ali-20-ch1` |
| `misir-ali-21` | যখন নামিবে আঁধার | `misir-ali-21-ch1` |
| `scifi-01` | তোমাদের জন্য ভালোবাসা | `scifi-01-ch1` |
| `scifi-02` | তারা তিন জন | `scifi-02-ch1` |
| `scifi-03` | অনন্ত নক্ষত্রবীথি | `scifi-03-ch1` |
| `scifi-04` | ফিহা সমীকরণ | `scifi-04-ch1` |
| `scifi-05` | ইমা | `scifi-05-ch1` |
| `scifi-06` | অন্যভুবন | `scifi-06-ch1` |
| `scifi-07` | ইরিনা | `scifi-07-ch1` |
| `scifi-08` | কুহক | `scifi-08-ch1` |
| `scifi-09` | শূন্য | `scifi-09-ch1` |
| `scifi-10` | নি | `scifi-10-ch1` |
| `scifi-11` | তাহারা | `scifi-11-ch1` |
| `scifi-12` | ওমেগা পয়েন্ট | `scifi-12-ch1` |
| `scifi-13` | দ্বিতীয় মানব | `scifi-13-ch1` |
| `scifi-14` | অঁহক | `scifi-14-ch1` |
| `scifi-15` | মানবী | `scifi-15-ch1` |
| `autobio-01` | বলপয়েন্ট | `autobio-01-ch1` |
| `autobio-02` | কাঠপেন্সিল | `autobio-02-ch1` |
| `autobio-03` | ফাউন্টেইন পেন | `autobio-03-ch1` |
| `autobio-04` | রংপেন্সিল | `autobio-04-ch1` |
| `autobio-05` | আমার ছেলেবেলা | `autobio-05-ch1` |
| `autobio-06` | কিছু শৈশব | `autobio-06-ch1` |
| `autobio-07` | হোটেল গ্রেভার ইন | `autobio-07-ch1` |
| `autobio-08` | অনন্ত অম্বরে | `autobio-08-ch1` |
| `autobio-09` | আমার আপন আঁধার | `autobio-09-ch1` |
| `autobio-10` | এই আমি | `autobio-10-ch1` |
| `autobio-11` | ছবি বানানোর গল্প | `autobio-11-ch1` |
| `autobio-12` | সকল কাঁটা ধন্য করে | `autobio-12-ch1` |
| `autobio-13` | এলেবেলে (১ম ও ২য় পর্ব) | `autobio-13-ch1`, `autobio-13-ch2` |
| `autobio-14` | হিজিবিজি | `autobio-14-ch1` |
| `autobio-15` | বসন্ত বিলাপ | `autobio-15-ch1` |
| `autobio-16` | নিউইয়র্কের নীলাকাশে ঝকঝকে রোদ | `autobio-16-ch1` |
| `autobio-17` | লিলাবতীর মৃত্যু | `autobio-17-ch1` |
| `story-01` | খাদক | `story-01-ch1` |
| `story-02` | অতিথি | `story-02-ch1` |
| `story-03` | জলিল সাহেবের পিটিশন | `story-03-ch1` |
| `story-04` | একজন সুখী মানুষ | `story-04-ch1` |
| `story-05` | বুড়ি | `story-05-ch1` |
| `story-06` | ফেরা | `story-06-ch1` |
| `story-07` | একজন ক্রীতদাস | `story-07-ch1` |
| `story-08` | তুচ্ছ | `story-08-ch1` |
| `story-09` | জীবন যাপন | `story-09-ch1` |
| `story-10` | সুখ-অসুখ | `story-10-ch1` |
| `story-11` | ফজলুল করিম সাহেবের ত্রাণকার্য | `story-11-ch1` |
| `story-12` | কুদ্দুসের একদিন | `story-12-ch1` |
| `story-13` | নেড়িকুকুর এবং আজহারউদ্দিন মন্ডল | `story-13-ch1` |
| `story-14` | সালাম সাহেবের পাপ | `story-14-ch1` |
| `story-love-01` | রূপা | `story-love-01-ch1` |
| `story-love-02` | একটি নীল বোতাম | `story-love-02-ch1` |
| `story-love-03` | কল্যাণীয়াসু | `story-love-03-ch1` |
| `story-love-04` | বীণার অসুখ | `story-love-04-ch1` |
| `story-love-05` | অচিন বৃক্ষ | `story-love-05-ch1` |
| `story-love-06` | কৃষ্ণপক্ষ | `story-love-06-ch1` |
| `story-love-07` | অপেক্ষা | `story-love-07-ch1` |
| `story-love-08` | শঙ্খমালা | `story-love-08-ch1` |
| `story-love-09` | আনন্দ বেদনার কাব্য | `story-love-09-ch1` |
| `story-love-10` | ভালোবাসার গল্প | `story-love-10-ch1` |
| `story-love-11` | সৌরভ | `story-love-11-ch1` |
| `story-love-12` | জলছবি | `story-love-12-ch1` |
| `story-love-13` | নন্দিনী | `story-love-13-ch1` |
| `story-love-14` | সম্পর্ক | `story-love-14-ch1` |
| `story-love-15` | লিপি | `story-love-15-ch1` |
| `story-love-16` | সঙ্গিনী | `story-love-16-ch1` |
| `story-love-17` | অপরাহ্ন | `story-love-17-ch1` |
| `story-love-18` | দ্বিতীয় জন | `story-love-18-ch1` |
| `story-love-19` | একালের শবে বরাত | `story-love-19-ch1` |
| `story-love-20` | কেটেছে একেলা বিরহের বেলা | `story-love-20-ch1` |
| `ghost-01` | ভয় | `ghost-01-ch1` |
| `ghost-02` | আয়না | `ghost-02-ch1` |
| `ghost-03` | রহস্য | `ghost-03-ch1` |
| `ghost-04` | গুণীন | `ghost-04-ch1` |
| `ghost-05` | ছায়াসঙ্গী | `ghost-05-ch1` |
| `ghost-06` | ওইজা বোর্ড | `ghost-06-ch1` |
| `ghost-07` | নিজাম সাহেবের ভূত | `ghost-07-ch1` |
| `ghost-08` | পিশাচ | `ghost-08-ch1` |
| `ghost-09` | জ্বিন-কফিল | `ghost-09-ch1` |
| `ghost-10` | যন্ত্র | `ghost-10-ch1` |
| `ghost-11` | বিভ্রম | `ghost-11-ch1` |
| `ghost-12` | জাদুকর | `ghost-12-ch1` |
| `ghost-13` | অশরীরী সুর | `ghost-13-ch1` |
| `ghost-14` | কবর | `ghost-14-ch1` |
| `ghost-15` | গন্ধ | `ghost-15-ch1` |
| `shuvro-01` | মেঘের ছায়া | `shuvro-01-ch1` |
| `shuvro-02` | দারুচিনি দ্বীপ | `shuvro-02-ch1` |
| `shuvro-03` | রূপালী দ্বীপ | `shuvro-03-ch1` |
| `shuvro-04` | শুভ্র | `shuvro-04-ch1` |
| `shuvro-05` | এই শুভ্র! এই | `shuvro-05-ch1` |
| `shuvro-06` | শুভ্র গেছে বনে | `shuvro-06-ch1` |
