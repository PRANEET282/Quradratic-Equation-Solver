def roots():
    if e1.get():
        if (int((e1.get())) == 0)==True:
            print("⚠️ 'a' cannot be zero!")
        elif ((type(e1.get()))==type("1"))==True:
            print("⚠️ Please enter valid numbers!")
        elif  (type(p) == type(1) and type(q) == type(1) and type(r) == type(1))==False:
            print("⚠️ Please enter valid numbers!")
    else:
        x=int(e1.get())
        y=int(e2.get())
        z=int(e3.get())
        p=x
        q=y
        r=z
        from math import sqrt
        import cmath
        k=-q
        l=(q**2)-(4*p*r)
        n=2*p
        if l>0:
            m=sqrt(l)
            d=((round(k)+m)/n)
            e=((round(k)-m)/n)
            print("The roots are :",d,',',e)
        elif l<0:
            f=abs(l)
            u1=round(k)+complex(0,sqrt(f))
            i1=u1/n
            u2=round(k)-complex(0,sqrt(f))
            i2=u2/n
            print("The roots are imaginary: ",i1,",",i2)
#GUI WINDOW
from tkinter import *
root=Tk()
root.geometry("575x444")
root.title("quadratic equation")
l1=Label(root,text="Compare your equation with this equation ax^2+bx+c=0\n fill the a,b and c value. ",font="arial 14 bold",bg="grey",width=50,pady=20,padx=100).grid(row=0,column=3)
l2=Label(root,text="Enter the value of a:",font="arial 10").grid(row=1,column=1)
l3=Label(root,text="Enter the value of b:",font="arial 10").grid(row=2,column=1)
l4=Label(root,text="Enter the value of c:",font="arial 10").grid(row=3,column=1)
b1=Button(root,text="submit",font="arial 10 bold",command=roots).grid(row=4,column=2)
e1=Entry(root)
e2=Entry(root)
e3=Entry(root)
e1.grid(row=1,column=2)
e2.grid(row=2,column=2)
e3.grid(row=3,column=2)
root.mainloop()

