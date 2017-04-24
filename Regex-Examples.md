import re

#print(re.split(r'\s*',tt)) ## bosluklara göre böl

#print(re.split(r'(\s*)',tt)) ## bosluklar dahil listele

#print(re.split(r'(s*)',tt)) ## s gördüğün yerde böl

#print(re.split(r'[a-f]', tt)) ## a den f e kadar olan tüm yazıları böl case-sensitivie

#print(re.split(r'(\s*)',tt),) ## bosluklar dahil listele

#print(re.split(r'\d',tt)) ## digits

#print(re.split(r'\D',tt)) ## anything but digits
 
#print(re.findall(r'\d',tt)) ## bölmeden 5 ve 6 yı bulur 

#print(re.findall(r'\d+',tt)) ## 1 ya da daha fazla pattern bak

#print(re.findall(r'\d+',tt)) ## 1 ya da daha fazla pattern bak

#print(re.findall(r'\d?',tt)) ## 0 ya da 1

#print(re.findall(r'\d+',tt)) ## 1 ya da daha fazla pattern bak

#print(re.findall(r'\d{1,5}',tt)) ## min 1 max 5 digits

#print(re.findall(r'\d{1,5}\s\w+',tt)) ## \s -> space  \w->numbers or letters

#print(re.findall(r'\d{1,5}\..',tt)) ## \. -> bildigimiz nokta  .->hersey olabilir ama newline degil

#print(re.findall(r'\d{1,5}\s\w+',tt)) ## \s -> space  \w->numbers or letters

#print(re.findall(r'?<=^NowPlaying)(.*)(?=♫)',tt) ## \s -> space  \w->numbers or letters

(re.findall(r'(?<=#NowPlaying)([^"]*)(?=♫)',tt))
