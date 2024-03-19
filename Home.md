## LAB 1
### Read a Text as Secret and covert to Binary then Embedded, Extract the Embedded Text from the Image
```

%Encoding the message
cover=imread('80.bmp'); % reads the image
[row,column]=size(cover); % calculates the size of the cover and
% stores the number of rows in row and the number of columns in column
L=256; % number of gray levels
stego=cover; % creates a copy of the original cover image named stego
 
message=input('Enter the message to be hidden: ','s');
len=strlength(message)*8; % calculates the length of the message in bits
ascii=uint8(message); % converts the message into ASCII values.
binary_separate=dec2bin(ascii,8); % converts each ASCII value into an 8-bit binary representation
binary_all=''; %binary_all will have the entire sequence of bits of the message
for i=1:strlength(message)
binary_all=append(binary_all,binary_separate(i,:));
end
 
count=1; %initializing count with 1
 % Nested loops iterate over each pixel of the cover image
for i=1:row
for j=1:column
%for every character in the message
if count<=len
%Obtain the LSB of the grey level of the pixel
LSB=mod(cover(i,j),2);
%Convert the bit from the message to numeric form
a=str2double(binary_all(count));
 
%Perform XOR operation between the bit and the LSB
temp=double(xor(LSB,a));
%Change the bit of the stego image accordingly
stego(i,j)=cover(i,j)+temp;
count=count+1;
end
end
end
 
subplot(1,2,1);
imshow(cover);
title('Cover Image');
 
subplot(1,2,2);
imshow(stego);
title('Stego Image');
 
```
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/d571edad-76aa-4fdc-9de5-ef012f482eb0)
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/f5d50744-1087-418a-86f9-b78e4277523a)
### Extracting the embedded text:
```
%Decoding the message
count=1;
message_in_bits='';
for i=1:row
for j=1:column
%For all the characters in the message
if count<=len
 
%Retrieve the LSB of the intensity level of the pixel
LSB=mod(stego(i,j),2);
 
%Append into message_in_bits to get bit sequence of message
message_in_bits=append(message_in_bits,num2str(LSB));
 
count=count+1;
end
end
end
 
%Converting the bit sequence into the original message
i=1;
original_message='';
while i<=len
%Take a set of 8 bits at a time
%Convert the set of bits to a decimal number
%Convert the decimal number which is the ascii value to its corresponding character
%Append the obtained character into the resultant string
original_message=append(original_message,char(bin2dec(message_in_bits(1,i:i+7))));
i=i+8;
end
 
disp(['The original message is: ',original_message]);
```
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/99a6572d-7e6d-432d-a44b-9fd68a07a36f)

## LAB 2
### Calculate the psnr for the Stego Image and Perform Visual Attack and Histogram Attack
```
% Calculate PSNR for the stego image
%psnr_value = psnr(stego, cover);
%disp(['PSNR for the stego image: ', num2str(psnr_value), ' dB']);
 
 % Convert images to double precision for calculations
originalImage = im2double(cover);
stegoImage = im2double(stego);

% Compute Mean Squared Error (MSE)
mse = sum(sum((originalImage - stegoImage) .^ 2)) / (numel(originalImage));

% Maximum pixel value (assuming 8-bit images)
maxPixelValue = 255;

% Calculate PSNR
psnr = 10 * log10((maxPixelValue ^ 2) / mse);

fprintf('Peak Signal-to-Noise Ratio (PSNR): %.2f dB\n', psnr);
```
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/ba3c8684-499d-4c04-b3a1-dad2184cb965)

## LAB 3
### Calculate the psnr for the Stego Image and Visual Attack and Histogram Attack for Sequential and Random LSB
```
% Visual Attack: Display the cover image and the stego image side by side for visual inspection
figure;
subplot(1,2,1);
imshow(cover);
title('Cover Image');
subplot(1,2,2);
imshow(stego);
title('Stego Image');
 
% Histogram Attack: Display the histograms of cover and stego images for comparison
figure;
subplot(2,1,1);
imhist(cover);
title('Histogram of Cover Image');
subplot(2,1,2);
imhist(stego);
title('Histogram of Stego Image');
```
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/96ea519d-e188-49fd-8514-82536a8700ba)
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/b42f3bb1-f281-4efc-a9a5-0da8c54c9ed8)

## LAB 4 JSTEG
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/a80b8330-b14e-4cd8-b2d9-0113e44cf0e1)
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/6c258705-8d24-476a-bdc9-16b0699900a3)


![image](https://github.com/ddeepika42/Stegnography/assets/59677495/652eebf5-969f-4e8f-a39a-73952e92cd0f)

## LAB 5
### Check the Maximum Payload jsteg can Embed:
```
% Read the cover image
coverImage = imread('Itachi_embedded.jpg');

% Determine image dimensions
[height, width, channels] = size(coverImage);

% Calculate color depth (bits per pixel)
colorDepth = channels * 8;

% Calculate payload capacity
payloadCapacity = height * width * colorDepth;

% Display the results
disp(['Image Dimensions: ', num2str(width), 'x', num2str(height)]);
disp(['Color Depth (Bits per Pixel): ', num2str(colorDepth)]);
disp(['Payload Capacity: ', num2str(payloadCapacity), ' bits']);

```
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/09e30349-10bf-497c-969f-585804ec66b6)

## LAB 6 
### Calculate the psnr for the Stego Image and Perform Visual Attack and Histogram Attack after jsteg:
```
% Load original and stego images
original_image = imread('Itachi.jpg');
stego_image = imread('Itachi_embedded.jpg');

% Display original and stego images
figure;
subplot(1, 2, 1);
imshow(original_image);
title('Original Image');
subplot(1, 2, 2);
imshow(stego_image);
title('Stego Image');

% Compute PSNR
mse = immse(original_image, stego_image);
max_pixel_value = double(max(original_image(:)));
psnr_value = 10 * log10((max_pixel_value^2) / mse);
fprintf('PSNR between original and stego image: %.2f dB\n', psnr_value);

% Visual Attack
% You can visually inspect the original and stego images and see if there are any noticeable differences.

% Histogram Attack
figure;
subplot(1, 2, 1);
histogram(original_image);
title('Original Image Histogram');
subplot(1, 2, 2);
histogram(stego_image);
title('Stego Image Histogram');

% You can visually compare the histograms of both images to see if there are any significant differences.

```

The original and the stego image and their histogram

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/b99bd59b-a7a1-4322-8379-8af9b6cd8e1b)

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/14aa0be9-420e-486c-977c-0793a3467576)
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/4a1a2ec0-aba0-4b92-8a6d-4411e000698a)

KALI:

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/e3b54f74-93a9-4649-a169-34feff7ca2ba)
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/50d16971-2bb9-4525-a40f-3fc62c70d474)
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/032fdf6b-2b15-4fea-893c-6fc2301d7d41)

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/aa4c572e-7906-47d6-a3bd-be20e94f2caa)

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/f594f57b-699f-4a65-a359-889af723da72)

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/c09bd08f-e927-46e6-a4db-13bad62a9c0f)

## LAB The maximum payload jsteg can embed:

### 4. Installation and implementation of jsteg.

-Download an image of any format and store it in the current directory 

-Create a sample txt file which contains the secret message which is to be embedded with the image.

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/5084a9b7-212f-4be0-8fec-01908d040b72)

Jsteg can be invoked by entering “jsteg”

-To hide the secret message, enter the command :``` jsteg hide <in.jpg> <secret file name> <out.jpg>```

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/0df9d57b-18fb-43a3-a122-c7cbf8261af2)

-To extract the secret image from the stego image, enter the following command:

```jsteg reveal <in.jpg> <output file name>```

### 5. Check the maximum payload jsteg can embed

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/97a1003c-b490-4601-b0f7-304724dd6e26)

-	First Paragraph: 990 characters 
-	Second Paragraph: 990 characters 
-	Third Paragraph: 335 characters
Total characters = 990 + 990 + 335 = 2,315 characters
-	Total bits = 2,315 characters * 8 bits/character
Total bits = 18,520 bits.

-When we try to add more than 18,520 bits the message won’t be embedded into the cover image.

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/b762dff7-126e-44f9-aacc-71aa8c29a8bd)

-Which means that the 2386 size of payload.txt can be embedded into the cover image. 
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/6a4298d6-345d-4b41-a838-c23f6a25e49c)

### 6.Calculate the psnr for the stego image, do visual attack and histogram attack after jsteg.

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/55afaee6-4c88-4efb-b53a-c8c926aaa089)

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/d0ad56c8-92bb-4107-b059-0ea15d9a4057)

Visual and histogram attack:

-Visual attack: 
* Involves using image processing tools available in Kali Linux along with manual inspection. 
* Use an image viewer or editor to open the stego image and visually inspect it for anomalies.

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/b43c240b-909b-48ad-baba-b3f01739c422)

![image](https://github.com/ddeepika42/Stegnography/assets/59677495/8921f120-8314-4a58-b978-1084db839170)
![image](https://github.com/ddeepika42/Stegnography/assets/59677495/c7757ec9-df72-4ac3-acc2-2ba9df6d89bb)








