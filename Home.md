.center {
  display: block;
  margin: auto;
}
# Introduction
![image](https://user-images.githubusercontent.com/44078732/85128572-896c2700-b26c-11ea-87b1-ec2e7150151d.png){: .center}

### \<Dementia Screening Test Model and Automated Inspection Methods using K-MMSE and CDT in the Mobile Environment\>

In recent, as the world's average life expectancy increases, the elderly population is rapidly increasing due to the low birth rate and the development of medical technology.
As a result, the number of dementia patients has gradually increased, and recently, the burden of the elderly with dementia has become a serious social problem. 

Dementia is a symptom group that it gradually progresses and has characteristics that become more serious, so it's important to diagnose early and treat. However, the existing dementia evaluation criterion such as MMSE are difficult to access because the standards are not uniform and have each different pros and cons. In addition, these are difficult to access because they are in written form.

Therefore, We propose and improved inspection technique and automated evaluation method by utilizing various personal information to make up for the above problems. Also, it is optimized for the mobile environment so that it can be easily accessed by various age groups as well as the elderly.
So it is expected to diagnosed early and treated.

# System Structure
![image](https://user-images.githubusercontent.com/44078732/85128313-f7fcb500-b26b-11ea-9b35-f3a25ed3bb6a.png)

The system structure for implementing the automated dementia evaluation scale of this study, and in this study, Google's Firebase was used to store user data.

The dementia test consists of a total of four sets, and the problems that make up each test are all obtained from Firebase. After the test, the score is calculated, and the next test can be scheduled and proceeded.

When all tests are completed, the degree of dementia is determined in the score calculation section and stored in Firebase.