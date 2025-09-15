# Technical Notes

This page collects technical issues, findings, and useful resources encountered during the project.  
It is intended to help team members avoid repeating the same problems and quickly find solutions.  

---

## Template 
### 1. Issue / Problem  
**Title:** Short and clear title of the problem  
**Description:** Briefly describe what the problem was (e.g., environment setup, dependency issue, external tool).  
**Error Message (if any):** Copy error log or screenshot (optional).  

### 2. Solution / Fix  
**Steps Taken:**  
- Step 1 …  
- Step 2 …  
- Step 3 …  

**References:**  
- Link 1  
- Link 2  

### 3. Notes / Tips  
Additional notes, workarounds, or reminders that may help in similar situations.  

## How to create a professor user
### Problem
**Title:** The user and Professor models are separated.
**Description:** This is how to create a professor user.

### Solution
Use a code like this
```js
/**
 * Creates an example professor-type user in the database for demonstration/testing purposes.
 * If a user with username 'prof.johndoe' does not exist, creates one with a related Professor record.
 * No user input is required; all values are hardcoded for test use.
 *
 * @returns {Promise<void>} Resolves when the user is created or already exists.
 */
async function createExampleProfessorUser() {
    try {
        const existingUser = await prisma.user.findUnique({
            where: { username: 'prof.johndoe' }
        })
        if (!existingUser) {
            const user = await prisma.user.create({
                data: {
                    name: 'John',
                    surname: 'Doe',
                    username: 'prof.johndoe',
                    password: 'testpassword',
                    verified: false,
                    professor: {
                        create: {
                            department: 'Computer Science'
                        }
                    }
                },
                include: { professor: true }
            })
            console.log('Created professor user:', user)
        } else {
            console.log('Professor user already exists:', existingUser)
        }
    } catch (error) {
        console.error('Error creating professor user:', error)
        throw error
    }
}
```
### 3. Notes
1. The professor is created inside the user.
2. This concept is also true for other types of users.

---
### 4. Prismaliser
I found this link during scrolling facebook feed [Prismaliser](https://prismaliser.app/).
This link can generate an easy ER Diagram. Just copy our prisma schema and paste it in the web. It will automatically generate our ER Diagram.
Be able to save in PNG file. Here's the example
<img width="2458" height="1979" alt="KU Connect Prisma Diagram" src="https://github.com/user-attachments/assets/d1992da8-7e9c-42dc-8c1d-5a10fb598229" />
