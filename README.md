# Particle-Project #
I was provided with an already written particle system that I was tasked with optimizing. With just some basic techniques and knowledge I managed to increase its speed. Below I just want to highlight some of the changes I made.

## Small improvments ##
### Replaced all doubles with floats
Upon starting this project doubles were constantly being used, but were costly and not necessary. Floats are in a single precision format, so they take up less memory and require less processing than a double would. Due to this I converted every double into a float

### Aligned all data to 16-bytes
Padding and alignment for each class was out of sorts, so I went through aligned each class to 16 bytes. Due to how memory is read in the CPU this alignment allows for easier retrival of memory from cache lines. As a result of this, aligning to 16-bytes across an entire will generally pick up speeds, since it improves overall memory access.

### Removed unnessary variables and code
Debugging not only involves fixing code, but also removing code that isn't needed anymore, especially since this is a Real-Time system, meaning extra code and calculations will slow it down. Take this constructor in the Matrix class from the Particle System for example. It performs Matrix Multiplication perfectly fine, but upon analyzing the system and doing the math myself I realized that certain values, such as 'm2', 'm3', 'm6', and 'm7' of every matrix was 0 and therefore anything involving them would either become 0 or be adding nothing. Due to this I took them out, as they were requiring the computer to make unneccary calculations. I also found many other areas in this math class where the variables would consistently be the same and therefore not needed or could be a constant. 

(Side Note: I completed this project a year ago and looking back I should have implementing an algorithm like Strassens would have been a whole lot better. But hey that's what learning is)

```C++

	//m
//	{	sx		1		0		0	}
//	{	1		sy		0		0	}
//	{	0		0		sz		0	}
//	{	1		1		1		1	}

	//Second Matrix
//	{	sx		1		0		0	}
//	{	0		sy		0		0	}
//	{	0		0		sz		0	}
//	{	0		0		0		1	}


Matrix Matrix::operator*(Matrix& secondMatrix)
{
	Matrix tmp;

	newMatrix.m0 = (m0 * secondMatrix.m0) + (m1 * secondMatrix.m4); //Origanlly included (m2*rhs.m8) + (m3*rhs.m12)
	newMatrix.m1 = (m0 * secondMatrix.m1) + (m1 * secondMatrix.m5); //Originally included (m2*rhs.m9) + (m3*rhs.m13)
	//newMatrix.m2 = (m0 * secondMatrix.m2) + (m1 * secondMatrix.m6) + (m2 * secondMatrix.m10) + (m3 * secondMatrix.m14); //Took this out, since it will always be 0
	//newMatrix.m3 = (m0 * secondMatrix.m3) + (m1 * secondMatrix.m7) + (m2 * secondMatrix.m11) + (m3 * secondMatrix.m15); //Took this out, since it will always be 0

	newMatrix.m4 = (m4 * secondMatrix.m0) + (m5 * secondMatrix.m4); //Originally included (m6*rhs.m8) + (m7*rhs.m12)
	newMatrix.m5 = (m4 * secondMatrix.m1) + (m5 * secondMatrix.m5); //Originally included (m6*rhs.m9) + (m7*rhs.m13)
	//newMatrix.m6 = (m4 * secondMatrix.m2) + (m5 * secondMatrix.m6) + (m6 * secondMatrix.m10) + (m7 * secondMatrix.m14); //Took this out, since it will always be 0
	//newMatrix.m7 = (m4 * secondMatrix.m3) + (m5 * secondMatrix.m7) + (m6 * secondMatrix.m11) + (m7 * secondMatrix.m15); //Took this out, since it will always be 0

	newMatrix.m8 = (m11 * secondMatrix.m12); //Originally included (m8*rhs.m0) + (m9*rhs.m4) + (m10*rhs.m8)
	newMatrix.m9 = (m11 * secondMatrix.m13); //Originally included (m8*rhs.m1) + (m9*rhs.m5) + (m10*rhs.m9)
	newMatrix.m10 = (m10 * secondMatrix.m10) + (m11 * secondMatrix.m14);  //Originally included (m8*rhs.m2) + (m9*rhs.m6)
	newMatrix.m11 = (m10 * secondMatrix.m11) + (m11 * secondMatrix.m15);  //Originally included (m8*rhs.m3) + (m9*rhs.m7)

	newMatrix.m12 = (m12 * secondMatrix.m0) + (m13 * secondMatrix.m4) + (m15 * secondMatrix.m12); //Originally included (m14*rhs.m8)
	newMatrix.m13 = (m12 * secondMatrix.m1) + (m13 * secondMatrix.m5) + (m15 * secondMatrix.m13); //Originally included (m14*rhs.m9)
	newMatrix.m14 = (m14 * secondMatrix.m10) + (m15 * secondMatrix.m14); //Originally included (m12*rhs.m2) + (m13*rhs.m6)
	newMatrix.m15 = (m14 * secondMatrix.m11) + (m15 * secondMatrix.m15); //Originally included (m12*rhs.m3) + (m13*rhs.m7)

	return tmp;
}
```

## Larger Edits
### Removed stl in Particle Emitter
Biggest improvement I made was removing the std::lists from the Particle Emitter.
```C++
class ParticleEmitter
{
public:
<...>
private:
<...>

//These std::lists are bad!
	std::list<Particle> drawBuffer;
	std::list<Particle> particle_list;
};

```
Being one of the best documented and tested libraries std is typically incedibly safe to use, but this may not be the case depending on what your program is trying to do. Cause based on context something like an std::list could be much less effecient than other methods. In the context of the Particle Emitter the use of an std::list is overkill as you it only needs to iterate through one particle at a time, something a single linked list could perform. 

Original Code
```C++
void ParticleEmitter::draw()
{
<...>
	// iterate throught the list of particles
	std::list<Particle>::iterator it;
	for( it = drawBuffer.begin(); it != drawBuffer.end(); ++it)
	{
	<...>
		// particle position
		Matrix transParticle;
		transParticle.setTransMatrix( &it->position );

		// rotation matrix
		Matrix rotParticle;
		rotParticle.setRotZMatrix( it->rotation );

		// pivot Point
		Matrix pivotParticle;
		Vect4D pivotVect;
		pivotVect.set(1.0, 0.0, -10.0);
		pivotVect = pivotVect * -20.0 * it->life;
		pivotParticle.setTransMatrix( &pivotVect );

		// scale Matrix
		Matrix scaleMatrix;
		scaleMatrix.setScaleMatrix( &it->scale );

		// total transformation of particle
		tmp = scaleMatrix * transCamera * transParticle * rotParticle * scaleMatrix;

		// ------------------------------------------------
		//  Set the Transform Matrix and Draws Triangle
		//  Note: 
		//       this method is using doubles... 
		//       there is a float version (hint)
		// ------------------------------------------------
		OpenGLDevice::SetTransformMatrixDouble((const double *)&tmp);

		// squirrel away matrix for next update
		tmp.get(Matrix::MatrixRow::MATRIX_ROW_0, &it->curr_Row0 );
		tmp.get(Matrix::MatrixRow::MATRIX_ROW_1, &it->curr_Row1 );
		tmp.get(Matrix::MatrixRow::MATRIX_ROW_2, &it->curr_Row2 );
		tmp.get(Matrix::MatrixRow::MATRIX_ROW_3, &it->curr_Row3 );

		// difference vector
		it->diff_Row0 = it->curr_Row0 - it->prev_Row0;
		it->diff_Row1 = it->curr_Row1 - it->prev_Row1;
		it->diff_Row2 = it->curr_Row2 - it->prev_Row2;
		it->diff_Row3 = it->curr_Row3 - it->prev_Row3;

	}
<...>
}
```
In the above version its looping through a list despite the fact that a single linked list could perform the same operation
In my version below I corrected this and utilized the 'ParticleHead*' that had already been created

My edited version
```C++
void ParticleEmitter::draw()
{
<...>
	// iterate throught the list of particles
	for (Particle* p = this->headParticle; p != 0; p = p->next)
	{
	<...>
		// particle position
		Matrix transParticle;
		transParticle.setTransMatrix(&p->position);

		// rotation matrix
		Matrix rotParticle;
		rotParticle.setRotZMatrix(p->rotation);

		// pivot Point
		Matrix pivotParticle;
		Vect4D pivotVect;
		pivotVect.set(1.0, 0.0, -10.0);
		pivotVect = pivotVect * -20.0 * p->life;
		pivotParticle.setTransMatrix(&pivotVect);

		// scale Matrix
		Matrix scaleMatrix;
		scaleMatrix.setScaleMatrix(&p->scale);

		// total transformation of particle
		tmp = scaleMatrix * transCamera * transParticle * rotParticle * scaleMatrix; //Proxy??

		OpenGLDevice::SetTransformMatrixFloat((const float*)&tmp);

		// squirrel away matrix for next update
		tmp.get(Matrix::MatrixRow::MATRIX_ROW_0, &p->curr_Row0);
		tmp.get(Matrix::MatrixRow::MATRIX_ROW_1, &p->curr_Row1);
		tmp.get(Matrix::MatrixRow::MATRIX_ROW_2, &p->curr_Row2);
		tmp.get(Matrix::MatrixRow::MATRIX_ROW_3, &p->curr_Row3);
	}
}

```
